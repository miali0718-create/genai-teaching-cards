---
title: FlashAttention：打破 GPU 記憶體頻寬牆的 IO 感知演算法
subtitle: 不改變注意力結果，改變資料在 HBM 與 SRAM 之間移動的方式
category: GPU / LLM 推論優化
tags: [FlashAttention, Transformer, Attention, HBM, SRAM, IO-aware]
date: 2026-12-03
---

# FlashAttention：打破 GPU 記憶體頻寬牆的 IO 感知演算法

## 核心主版面

### 一句話理解

標準注意力不只要做大量乘加，還會產生 $N\times N$ 的注意力分數與權重矩陣。若把這些中間矩陣寫入 GPU 的高頻寬記憶體（HBM），之後再讀回，資料搬運可能成為瓶頸。

**FlashAttention 是 IO 感知（IO-aware）的精確注意力演算法：把資料切成小區塊，在 GPU 上較小但較快的 SRAM（如 shared memory）內重用與更新中間結果，避免把完整的 $N\times N$ 矩陣寫回 HBM。**

### 經典公式：注意力在算什麼？

對長度為 $N$、每個向量維度為 $d$ 的輸入，注意力為：

$$
\operatorname{Attention}(Q,K,V)
=\operatorname{softmax}\left(\frac{QK^\mathsf{T}}{\sqrt{d_k}}\right)V
$$

其中 $Q,K,V\in\mathbb{R}^{N\times d}$。$QK^\mathsf{T}$ 會形成 $N\times N$ 分數矩陣；Softmax 將每一列轉成權重，再乘上 $V$ 得到輸出。

直接分階段計算時，分數或 Softmax 權重矩陣可能被寫入 HBM，再由下一個運算讀回。序列越長，這個中間矩陣越大：記憶體需求為 $O(N^2)$ 個元素，搬運也會帶來可觀成本。

### FlashAttention 的關鍵：分塊計算、在線 Softmax

1. 將 $Q$ 切成 Query 區塊，$K,V$ 切成較小的區塊。
2. 把目前計算所需的區塊載入快速 SRAM，計算局部的 $QK^\mathsf{T}$ 分數。
3. 不保存整張注意力矩陣；逐區塊更新每列的最大值、指數和，以及加權 $V$ 的累積結果。
4. 完成所有區塊後，以累積的指數和正規化，得到與標準注意力相同的結果（忽略浮點運算次序造成的微小差異）。

以穩定 Softmax 為例，對一列分數 $s_j$ 維護最大值 $m$、指數和 $\ell$ 與加權輸出累積量 $u$：

$$
m=\max_j s_j,\qquad
\ell=\sum_j e^{s_j-m},\qquad
u=\sum_j e^{s_j-m}v_j,\qquad
o=\frac{u}{\ell}
$$

當新區塊到來時，先令 $m'=\max(m,\max_{j\in\mathrm{block}}s_j)$，再以新的最大值重縮放舊累積量並併入該區塊：

$$
\ell'=e^{m-m'}\ell+\sum_{j\in\mathrm{block}}e^{s_j-m'},
\qquad
u'=e^{m-m'}u+\sum_{j\in\mathrm{block}}e^{s_j-m'}v_j
$$

這個在線更新讓每一列只需保留小型統計量與輸出累積，不必把整列權重矩陣留在 HBM。

### HBM 與 SRAM：複雜度對比

以下以「把完整分數／權重矩陣物化到 HBM」的標準實作作為基準，$M$ 表示可用 SRAM 容量（以元素數計），並假設 $d\le M\le Nd$。IO 複雜度計算的是資料搬移量，不是乘加運算量。

| 衡量項目 | 標準物化注意力 | FlashAttention（分塊） |
|---|---|---|
| HBM 與 SRAM 間的主要搬移量 | $\Theta(Nd+N^2)$ 個元素；輸入／輸出約 $Nd$，另有分數與權重矩陣的讀寫 | $\Theta(Nd+N^2d^2/M)$ 個元素 |
| 最大中間資料 | HBM 中約 $N^2$ 個分數／權重元素 | 不在 HBM 物化完整矩陣；SRAM 保留目前區塊與統計量，容量受 $M$ 限制 |
| SRAM 工作方式 | 依實作與 tile 大小而異；中間矩陣若寫回 HBM，後續階段須再載入 | 在 SRAM 中重用 $Q,K,V$ 區塊，逐塊更新 Softmax 與輸出 |
| 對長序列的影響 | $N^2$ 中間矩陣帶來顯著記憶體流量與空間壓力 | 降低 HBM 流量與中間空間；注意力算術量仍約為 $\Theta(N^2d)$ |

FlashAttention 的標準 HBM IO 上界可寫為：

$$
\operatorname{IO}_{\mathrm{HBM}}
=O\left(Nd+\frac{N^2d^2}{M}\right)
$$

若用 $B_r\times B_c$ 的 Query-Key tile，並只計算 tile 級的 SRAM 數值搬移（不計暫存器內部重用），一種簡化的 FlashAttention 讀寫估算為：

$$
\operatorname{IO}_{\mathrm{SRAM}}
=O\left(Nd+\frac{N^2d}{B_r}+\frac{N^2d}{B_c}+N^2\right)
$$

各項對應輸入區塊載入、跨區塊重用的 $K,V$ 與輸出累積量，以及局部分數區塊。這是指定分塊排程下的粗略 tile 級估算，不是所有 GPU kernel 共用的標準界限；暫存器配置、融合方式及 SRAM bank 存取都會改變實際讀寫數。FlashAttention 的常見理論保證聚焦於 HBM 與 SRAM 間的搬移量；其 SRAM 工作集約為 $O(M)$。相較之下，標準物化流程會將約 $N^2$ 個中間元素寫入並讀出 HBM。重點是**用有限 SRAM 做區塊內重用，避免 $N^2$ 中間矩陣往返 HBM**，而不是宣稱 SRAM 存取或計算量消失。

### 重要：省搬運，不是省掉注意力本身

- **保持精確注意力**：演算法仍計算完整注意力結果，不是把遠處 token 忽略掉的近似法；實際數值可能因浮點運算順序而略有差異。
- **降低 HBM IO**：融合計算並重用 SRAM 中的區塊，避免分數與權重矩陣反覆寫入、讀出 HBM。
- **算術複雜度仍在**：稠密注意力的乘加工作仍與 $N^2d$ 同階。它主要打破的是資料搬運瓶頸，不是把完整注意力運算變成線性時間。
- **需要合適的硬體與核心實作**：收益取決於 GPU、資料型別、區塊配置與序列長度。

---

## 補充區域

### HBM 與 SRAM 是什麼？

- **HBM（High-Bandwidth Memory）**：GPU 外部的高頻寬記憶體，容量大、速度比片上 SRAM 慢；模型張量及長序列中間結果通常放在這裡。
- **SRAM（Static Random-Access Memory）**：GPU 內部較小、存取較快的片上記憶體，例如 shared memory；適合暫存 tile，讓運算單元重複使用資料。
- **IO 感知（IO-aware）**：設計演算法時，把資料跨記憶體層級搬動的成本納入考量；目標是在有限快速記憶體中安排重用，減少較慢層級的往返。

### 為什麼 HBM IO 公式有 $M$？

FlashAttention 將矩陣切成能放入 SRAM 的區塊。區塊可在 SRAM 中重用，但每個 Query 區塊仍需逐批處理 Key/Value；SRAM 越大，理想情況下可使用較大的 tile、減少重複載入。理論界限

$$
O\left(Nd+\frac{N^2d^2}{M}\right)
$$

描述 HBM 與 SRAM 間搬移元素數的漸進上界，並非 GPU 實際耗時公式。實際延遲還受頻寬、運算吞吐量、佔用率與 kernel 實作影響。

### 與 KV Cache 的分工

KV Cache 在自回歸 Decode 中保存先前 token 的 Key、Value，避免重新計算它們；FlashAttention 則以 IO 感知方式計算注意力、減少中間資料搬運。兩者解決的瓶頸不同，也可在同一個推論系統中搭配使用。
