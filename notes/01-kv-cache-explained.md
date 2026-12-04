---
title: KV Cache 推論加速：用記憶體換取時間的藝術
subtitle: 拆解 Transformer 自回歸生成如何重用已計算的注意力資訊
category: LLM 推論優化
tags: [Transformer, Self-Attention, KV Cache, LLM]
date: 2026-12-02
---

# KV Cache 推論加速：用記憶體換取時間的藝術

## 核心主版面

### 一句話理解

大型語言模型（LLM）一次只生成一個 token。生成新 token 時，它需要參考前文；但前文的 Key（鍵）與 Value（值）早已計算過，而且不會因為後面又多了文字而改變。

**KV Cache 就是把這些已算好的 $K$ 和 $V$ 暫存在記憶體中，下一步直接重用：以額外記憶體，換掉重複計算。**

### Attention 如何「查詢」前文？

在每一層的注意力計算中，當前 token 產生 Query（$Q$），前文提供 Key（$K$）與 Value（$V$）。$Q$ 和各個 $K$ 比較，得到注意力權重，再用權重加總 $V$：

$$
\operatorname{Attention}(Q,K,V)
=\operatorname{softmax}\left(\frac{QK^\mathsf{T}}{\sqrt{d_k}}\right)V
$$

- **$Q$（查詢）**：目前這個 token 想從上下文找什麼。
- **$K$（鍵）**：每個 token 提供的比對特徵。
- **$V$（值）**：每個 token 提供的內容；依照注意力權重取用。
- **$d_k$**：Key 向量的維度；除以 $\sqrt{d_k}$ 可避免內積數值過大，讓 Softmax 較穩定。

### 快取如何隨生成更新？

假設正在處理第 $t$ 個 token。模型只需為這個新 token 算出 $q_t,k_t,v_t$，把新 $k_t,v_t$ 接到過去的快取：

$$
K_{1:t}=\operatorname{Concat}(K_{1:t-1},k_t),
\qquad
V_{1:t}=\operatorname{Concat}(V_{1:t-1},v_t)
$$

接著用當前的 $q_t$ 查詢累積到第 $t$ 個 token 的快取：

$$
o_t=\operatorname{softmax}\left(\frac{q_tK_{1:t}^{\mathsf T}}{\sqrt{d_k}}\right)V_{1:t}
$$

在因果注意力（causal attention）下，位置 $t$ 不會讀取未來位置。過去位置的隱藏狀態不會因為未來 token 加入而改變，因此已計算的 $K,V$ 可以重用。這裡的 $K,V$ 是**各 Transformer 層各自保存**的。

### 有快取與無快取：差在哪裡？

| | 不使用 KV Cache | 使用 KV Cache |
|---|---|---|
| 每一步處理 | 重新輸入整段前文，重算其中各 token 的表示與 $K,V$ | 只處理新 token，讀取舊 $K,V$，再追加新項 |
| 重複工作 | 前文的投影與中間結果反覆計算 | 避免重算前文的 $K,V$ 及相關前綴計算 |
| 代價 | 計算量與延遲較高 | 快取隨上下文與批次增長，佔用更多記憶體 |

> **重要：KV Cache 不會讓注意力成本完全變成線性。** 每個新 token 仍要和所有歷史 Key 比較；生成長度為 $N$ 時，這部分總工作量仍隨上下文累積而增加。快取主要省下的是每一步重複處理舊 token 的工作。

### 推論的兩個階段

1. **Prefill（預填充）**：模型一次處理輸入提示詞，建立各層的 $K,V$ 快取，並產生第一個輸出 token。通常可平行處理整段輸入，偏向計算密集。
2. **Decode（逐步解碼）**：每一步輸入新 token，讀取既有快取、計算注意力並追加新的 $K,V$，再預測下一個 token。這時常受記憶體頻寬與快取讀取量影響。

**記憶口訣：Prefill 建快取；Decode 讀快取、長快取。**

---

## 補充區域

### KV Cache 佔多少記憶體？

若每個快取數值使用 $b$ bytes，忽略額外配置與對齊開銷，快取容量可估為：

$$
M_{\mathrm{KV}}
=2LBSn_{\mathrm{KV}}d_{\mathrm{head}}b
\quad\text{bytes}
$$

- 第一個 $2$：同時儲存 Key 和 Value。
- $L$：Transformer 層數；$B$：批次中的序列數。
- $S$：每條序列目前的 token 數（輸入加上已生成部分）。
- $n_{\mathrm{KV}}$：每層 Key/Value 頭數；$d_{\mathrm{head}}$：每個頭的維度。
- $b$：每個元素的位元組數，例如 FP16/BF16 通常是 $2$ bytes。

**例子：** 若 $L=32$、$n_{\mathrm{KV}}=8$、$d_{\mathrm{head}}=128$、$S=8192$、$B=1$，且使用 FP16，則約需：

$$
2\times32\times1\times8192\times8\times128\times2
=1{,}073{,}741{,}824\ \text{bytes}
\approx 1\ \text{GiB}
$$

批次數或上下文長度增加時，容量大致同比增加。實際用量還會受模型配置、快取精度及實作方式影響。

### 為什麼有些模型較省 KV 記憶體？

- **MHA（Multi-Head Attention）**：各注意力頭通常各有一組 $K,V$。
- **MQA（Multi-Query Attention）**：多個 Query 頭共用一組 $K,V$，可大幅減少快取容量。
- **GQA（Grouped-Query Attention）**：多個 Query 頭分組共用 $K,V$，在容量與模型品質間折衷。

因此估算容量時應使用 **KV 頭數 $n_{\mathrm{KV}}$**，而不是直接拿 Query 頭數代入。

### 快取的邊界與取捨

- KV Cache 省時間但耗記憶體；長上下文或高併發可能讓可用 GPU 記憶體不足。
- Cache 不是永久記憶，也不代表模型理解或記住了對話；它只是當次生成中可重用的中間張量。
- 分頁式快取管理（例如 PagedAttention）可更有效率地配置與管理快取區塊，但不會消除保存 $K,V$ 本身所需的容量。
