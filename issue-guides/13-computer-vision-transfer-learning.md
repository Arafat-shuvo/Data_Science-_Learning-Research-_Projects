# Image Classification and Transfer Learning

## Workflow
1. Define classes and whether prediction is image-level or subject-level.
2. Audit labels, duplicates, corrupted files, resolution, and class balance.
3. Split by subject/source where related images could cross partitions.
4. Establish a simple CNN baseline.
5. Fine-tune a pretrained backbone such as ResNet or EfficientNet.
6. Compare frozen-backbone and full fine-tuning.
7. Evaluate per-class metrics, confusion matrix, calibration, and failure cases.
8. Export inference preprocessing and model metadata.

## Training considerations
- Apply augmentation only to training data and only when semantically valid.
- Use the pretrained model's required normalization.
- Keep test data untouched until final evaluation.
- Monitor validation metrics and retain the best checkpoint.

## Example head
```python
import torch.nn as nn
from torchvision.models import resnet18, ResNet18_Weights
model = resnet18(weights=ResNet18_Weights.DEFAULT)
model.fc = nn.Linear(model.fc.in_features, num_classes)
```

## Acceptance checklist
- [ ] Compare scratch baseline and transfer learning.
- [ ] Prevent near-duplicate and subject leakage.
- [ ] Report macro-F1 and per-class recall.
- [ ] Include reproducible inference code and model metadata.