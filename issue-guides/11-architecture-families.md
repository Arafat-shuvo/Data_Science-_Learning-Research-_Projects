# Deep Learning Architecture Families

## CNN
Image tensor → convolution → normalization/activation → pooling or strided convolution → repeated feature stages → global pooling → task head. CNNs exploit local connectivity and shared weights.

## RNN
At time step t, hidden state h_t = f(x_t, h_(t-1)). Recurrent state carries sequence context, but vanilla RNNs can suffer vanishing/exploding gradients and limited long-range memory.

## LSTM
Input, forget, and output gates regulate a cell state, providing a controlled memory path for longer dependencies.

## Transformer
Tokens → embeddings and positional information → repeated multi-head self-attention/feed-forward blocks with residual connections and normalization → task head. Full self-attention has quadratic sequence-length cost.

## Comparison dimensions
| Family | Strength | Limitation |
|---|---|---|
| CNN | Spatial locality and image efficiency | Long-range context may need additional mechanisms |
| RNN | Sequential modeling | Sequential computation and optimization difficulty |
| LSTM/GRU | Gated sequence memory | Recurrent throughput limits |
| Transformer | Global attention and parallel training | Memory/compute demand and data requirements |

## Acceptance checklist
- [ ] Diagrams match the forward pass.
- [ ] Include tensor shapes, equations, complexity, use cases, and limitations.
- [ ] Distinguish architecture families from specific variants.
- [ ] Cite original papers or authoritative references.