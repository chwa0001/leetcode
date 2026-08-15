# Multi-Head Attention Implementation in PyTorch

## Problem

Implement **Multi-Head Self-Attention** from scratch using PyTorch.

This is one of the core building blocks of Transformer models.

---

## Key Idea

Multi-head attention allows the model to attend to different representation subspaces at the same time.

Instead of computing attention once over the full embedding dimension, we split the embedding into multiple heads.

Each head performs scaled dot-product attention independently.

Then we concatenate all heads back together and apply a final linear projection.

---

## Attention Formula

```text
Attention(Q, K, V) = softmax(QKᵀ / sqrt(d_k)) V
```

Where:

- `Q` = Query
- `K` = Key
- `V` = Value
- `d_k` = dimension of each attention head

The division by `sqrt(d_k)` prevents the dot products from becoming too large, which helps stabilize softmax.

---

## Shape Transformation

```text
Input:
[B, T, E]

After splitting heads:
[B, H, T, D]

Where:
B = batch size
T = sequence length
E = embedding dimension
H = number of heads
D = head dimension = E / H
```

Example:

```text
embed_dim = 16
num_heads = 4

head_dim = 16 / 4 = 4
```

So each head attends over a 4-dimensional subspace.

---

## PyTorch Implementation

```python
import torch
import torch.nn as nn
import torch.nn.functional as F
import math


class MultiHeadAttention(nn.Module):
    def __init__(self, embed_dim: int, num_heads: int, dropout: float = 0.1):
        super().__init__()

        assert embed_dim % num_heads == 0, "embed_dim must be divisible by num_heads"

        self.embed_dim = embed_dim
        self.num_heads = num_heads
        self.head_dim = embed_dim // num_heads

        # Linear projections for Q, K, V
        self.q_proj = nn.Linear(embed_dim, embed_dim)
        self.k_proj = nn.Linear(embed_dim, embed_dim)
        self.v_proj = nn.Linear(embed_dim, embed_dim)

        # Final output projection
        self.out_proj = nn.Linear(embed_dim, embed_dim)

        self.dropout = nn.Dropout(dropout)

    def forward(self, x, mask=None):
        """
        x:    [batch_size, seq_len, embed_dim]
        mask: optional attention mask

        return:
        out:  [batch_size, seq_len, embed_dim]
        attn: [batch_size, num_heads, seq_len, seq_len]
        """

        batch_size, seq_len, embed_dim = x.shape

        # 1. Project input into Q, K, V
        Q = self.q_proj(x)  # [B, T, E]
        K = self.k_proj(x)  # [B, T, E]
        V = self.v_proj(x)  # [B, T, E]

        # 2. Split into multiple heads
        Q = Q.view(batch_size, seq_len, self.num_heads, self.head_dim)
        K = K.view(batch_size, seq_len, self.num_heads, self.head_dim)
        V = V.view(batch_size, seq_len, self.num_heads, self.head_dim)

        # [B, T, H, D] -> [B, H, T, D]
        Q = Q.transpose(1, 2)
        K = K.transpose(1, 2)
        V = V.transpose(1, 2)

        # 3. Scaled dot-product attention
        scores = torch.matmul(Q, K.transpose(-2, -1))
        scores = scores / math.sqrt(self.head_dim)

        # scores: [B, H, T, T]

        if mask is not None:
            # mask should be broadcastable to [B, H, T, T]
            scores = scores.masked_fill(mask == 0, float("-inf"))

        attn = F.softmax(scores, dim=-1)
        attn = self.dropout(attn)

        # 4. Weighted sum of values
        context = torch.matmul(attn, V)  # [B, H, T, D]

        # 5. Combine heads
        context = context.transpose(1, 2)  # [B, T, H, D]
        context = context.contiguous().view(batch_size, seq_len, self.embed_dim)

        # 6. Final output projection
        out = self.out_proj(context)

        return out, attn
```

---

## Example Usage

```python
batch_size = 2
seq_len = 5
embed_dim = 16
num_heads = 4

x = torch.randn(batch_size, seq_len, embed_dim)

mha = MultiHeadAttention(embed_dim=embed_dim, num_heads=num_heads)

out, attn = mha(x)

print(out.shape)   # torch.Size([2, 5, 16])
print(attn.shape)  # torch.Size([2, 4, 5, 5])
```

---

## Causal Mask for Decoder-Only Models

For autoregressive models like GPT, each token should only attend to previous tokens and itself.

We use a lower-triangular causal mask.

```python
seq_len = 5

causal_mask = torch.tril(torch.ones(seq_len, seq_len))
causal_mask = causal_mask.unsqueeze(0).unsqueeze(0)
# shape: [1, 1, T, T]

out, attn = mha(x, mask=causal_mask)
```

The mask looks like this:

```text
1 0 0 0 0
1 1 0 0 0
1 1 1 0 0
1 1 1 1 0
1 1 1 1 1
```

This means token `i` can only attend to tokens `0 ... i`.

---

## Step-by-Step Explanation

### Step 1: Project Input into Q, K, V

```python
Q = self.q_proj(x)
K = self.k_proj(x)
V = self.v_proj(x)
```

Input shape:

```text
[B, T, E]
```

Output shape for each projection:

```text
[B, T, E]
```

Each token is transformed into three different vectors:

- Query: what this token is looking for
- Key: what this token offers for matching
- Value: the information this token carries

---

### Step 2: Split into Multiple Heads

```python
Q = Q.view(batch_size, seq_len, self.num_heads, self.head_dim)
Q = Q.transpose(1, 2)
```

Shape changes:

```text
[B, T, E]
-> [B, T, H, D]
-> [B, H, T, D]
```

This allows attention to be computed separately for each head.

---

### Step 3: Compute Attention Scores

```python
scores = torch.matmul(Q, K.transpose(-2, -1))
scores = scores / math.sqrt(self.head_dim)
```

Shape:

```text
Q: [B, H, T, D]
Kᵀ: [B, H, D, T]

scores: [B, H, T, T]
```

Each token compares itself with every other token.

---

### Step 4: Apply Softmax

```python
attn = F.softmax(scores, dim=-1)
```

Softmax converts raw attention scores into probabilities.

Each row sums to 1.

---

### Step 5: Apply Attention to Values

```python
context = torch.matmul(attn, V)
```

Shape:

```text
attn: [B, H, T, T]
V:    [B, H, T, D]

context: [B, H, T, D]
```

This creates a weighted combination of values for each token.

---

### Step 6: Concatenate Heads

```python
context = context.transpose(1, 2)
context = context.contiguous().view(batch_size, seq_len, self.embed_dim)
```

Shape:

```text
[B, H, T, D]
-> [B, T, H, D]
-> [B, T, E]
```

All attention heads are merged back into the original embedding dimension.

---

### Step 7: Final Output Projection

```python
out = self.out_proj(context)
```

This mixes information across all heads.

Final output shape:

```text
[B, T, E]
```

---

## Interview Explanation

In an interview, explain it like this:

> Multi-head attention first projects the input into query, key, and value vectors. Then it splits the embedding dimension into several heads. Each head independently computes scaled dot-product attention, allowing the model to focus on different relationships between tokens. After attention is computed, all heads are concatenated and passed through a final linear layer.

---

## Time Complexity

For sequence length `T` and embedding dimension `E`:

```text
O(T²E)
```

The expensive part is computing the attention matrix:

```text
QKᵀ -> [T, T]
```

So attention becomes expensive for long sequences.

---

## Space Complexity

```text
O(T²)
```

Because the attention matrix has shape:

```text
[B, H, T, T]
```

---

## Common Pitfalls

### 1. Forgetting `embed_dim % num_heads == 0`

The embedding dimension must be divisible by the number of heads.

```python
assert embed_dim % num_heads == 0
```

---

### 2. Forgetting `.contiguous()` Before `.view()`

After transpose, the tensor may not be contiguous in memory.

So this is safer:

```python
context = context.transpose(1, 2)
context = context.contiguous().view(batch_size, seq_len, self.embed_dim)
```

---

### 3. Wrong Mask Shape

The mask should be broadcastable to:

```text
[B, H, T, T]
```

For causal self-attention, use:

```python
mask = torch.tril(torch.ones(T, T))
mask = mask.unsqueeze(0).unsqueeze(0)
```

Shape:

```text
[1, 1, T, T]
```

---

## Summary

Multi-head attention contains these main steps:

1. Project input into `Q`, `K`, and `V`
2. Split into multiple heads
3. Compute scaled dot-product attention
4. Apply optional mask
5. Apply softmax
6. Multiply attention weights with `V`
7. Concatenate heads
8. Apply final output projection

This is the core mechanism behind Transformer models such as BERT, GPT, T5, and many modern LLMs.
