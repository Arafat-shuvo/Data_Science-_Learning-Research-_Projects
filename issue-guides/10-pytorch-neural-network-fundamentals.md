# Neural Network Fundamentals with PyTorch

## Topics
- Tensor creation, shape, dtype, device, broadcasting, and batching.
- Autograd and computational graphs.
- nn.Module, parameters, layers, activations, and initialization.
- Loss functions, optimizers, learning rates, schedulers, and regularization.
- Dataset/DataLoader, batching, transforms, and checkpointing.
- Training/validation loops, inference mode, GPU memory, and profiling.

## Minimal training step
```python
import torch
from torch import nn
model = nn.Sequential(nn.Linear(20, 64), nn.ReLU(), nn.Linear(64, 2))
optimizer = torch.optim.AdamW(model.parameters(), lr=1e-3)
criterion = nn.CrossEntropyLoss()
for features, labels in train_loader:
    optimizer.zero_grad(set_to_none=True)
    loss = criterion(model(features), labels)
    loss.backward()
    optimizer.step()
```

## Experiments
- Train an MLP on a small tabular or image dataset.
- Compare SGD and AdamW under controlled conditions.
- Plot learning curves and diagnose overfitting.
- Save/reload state_dict and verify inference equivalence.

## Acceptance checklist
- [ ] Document model/data/loss tensor shapes.
- [ ] Validate with model.eval() and torch.no_grad().
- [ ] Record seeds, versions, and device.
- [ ] Save model and optimizer state for resumable training.