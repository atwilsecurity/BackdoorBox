# BackdoorBox: Comprehensive Usage Guide

## Table of Contents
1. [Introduction](#introduction)
2. [Installation](#installation)
3. [Quick Start](#quick-start)
4. [Attack Methods](#attack-methods)
5. [Defense Methods](#defense-methods)
6. [Dataset Preparation](#dataset-preparation)
7. [Advanced Usage](#advanced-usage)
8. [Visualization Tools](#visualization-tools)
9. [Troubleshooting](#troubleshooting)
10. [Contributing](#contributing)

## Introduction

BackdoorBox is an open-source Python toolbox for implementing and evaluating backdoor attacks and defenses on deep neural networks. This guide provides detailed instructions on how to use the toolbox effectively for both research and educational purposes.

### Key Features
- **Unified Framework**: All methods implemented with consistent interfaces
- **Flexibility**: Easy to use with custom datasets and models
- **Comprehensive**: Includes 15+ attack methods and 10+ defense strategies
- **Well-Documented**: Example code for every implemented method

## Installation

### Prerequisites
- Python 3.8+
- CUDA 11.1 (for GPU support)
- 8GB+ RAM (16GB recommended for large models)

### Step-by-Step Installation

1. **Clone the Repository**
```bash
git clone https://github.com/THUYimingLi/BackdoorBox.git
cd BackdoorBox
```

2. **Create Virtual Environment**
```bash
# Using conda (recommended)
conda create -n backdoorbox python=3.8
conda activate backdoorbox

# OR using venv
python -m venv backdoorbox_env
source backdoorbox_env/bin/activate  # On Windows: backdoorbox_env\Scripts\activate
```

3. **Install Dependencies**
```bash
pip install -r requirements.txt
```

4. **Verify Installation**
```bash
python -c "import core; print('BackdoorBox installed successfully!')"
```

## Quick Start

### Running Your First Attack (BadNets on CIFAR-10)

1. **Prepare the Dataset** (see [Dataset Preparation](#dataset-preparation) for details)
```bash
# Download and organize CIFAR-10
python scripts/download_cifar10.py  # You'll need to create this or download manually
```

2. **Run the Attack**
```bash
python Attack_BadNets.py
```

3. **Check Results**
- Training logs: `./core/experiments/train_poisoned_*/log.txt`
- Model checkpoints: `./core/experiments/train_poisoned_*/ckpt_epoch_*.pth`

### Running Your First Defense (ShrinkPad)

1. **Use a Poisoned Model** (from the attack above)
```bash
python Defense_ShrinkPad.py
```

2. **View Defense Results**
- Defense metrics: `./core/experiments/*_test_*/log.txt`

## Attack Methods

### Available Attacks

| Attack Type | Methods | Key Characteristics |
|------------|---------|---------------------|
| **Poison-Only** | BadNets, Blended, Refool, BATT, AdaptivePatch | Modifies training data only |
| **Clean-Label** | LabelConsistent, TUAP, SleeperAgent | Maintains correct labels |
| **Sample-Specific** | ISSBA, WaNet, LIRA | Unique triggers per sample |
| **Training-Controlled** | Blind, IAD, PhysicalBA, LIRA | Controls training process |

### Detailed Attack Usage

#### BadNets Attack

BadNets is the first backdoor attack method that embeds a simple pattern trigger.

**Basic Usage:**
```python
import core
import torch
import torchvision

# 1. Setup dataset
dataset = torchvision.datasets.DatasetFolder
trainset = dataset(root='./data/cifar10/train', ...)
testset = dataset(root='./data/cifar10/test', ...)

# 2. Define trigger pattern (3x3 white square)
pattern = torch.zeros((1, 32, 32), dtype=torch.uint8)
pattern[0, -3:, -3:] = 255  # Bottom-right corner
weight = torch.zeros((1, 32, 32), dtype=torch.float32)
weight[0, -3:, -3:] = 1.0

# 3. Configure attack
badnets = core.BadNets(
    train_dataset=trainset,
    test_dataset=testset,
    model=core.models.ResNet(18),
    loss=nn.CrossEntropyLoss(),
    y_target=1,                    # Target class
    poisoned_rate=0.05,            # 5% poisoning rate
    pattern=pattern,
    weight=weight,
    poisoned_target_transform_index=0,
    schedule={'seed': 1024, 'epochs': 200, 'lr': 0.1}
)

# 4. Train poisoned model
badnets.train()

# 5. Get poisoned dataset and model
poisoned_dataset = badnets.get_poisoned_dataset()
poisoned_model = badnets.get_model()
```

**Advanced Configuration:**
```python
# Custom trigger patterns
def create_custom_trigger(size=32, trigger_type='checkerboard'):
    pattern = torch.zeros((3, size, size), dtype=torch.uint8)
    if trigger_type == 'checkerboard':
        pattern[:, ::2, ::2] = 255
        pattern[:, 1::2, 1::2] = 255
    elif trigger_type == 'cross':
        pattern[:, size//2-1:size//2+1, :] = 255
        pattern[:, :, size//2-1:size//2+1] = 255
    return pattern

# Custom training schedule
schedule = {
    'seed': 1024,
    'epochs': 200,
    'lr': 0.1,
    'lr_decay_ratio': 0.1,
    'lr_decay_epoch': [100, 150],
    'batch_size': 128,
    'num_workers': 4,
    'momentum': 0.9,
    'weight_decay': 5e-4,
    'gamma': 0.1,
    'device': 'cuda:0',
    'CUDA_VISIBLE_DEVICES': '0,1,2,3'
}
```

#### Blended Attack

Blended attack uses alpha-blending to create invisible triggers.

**Usage Example:**
```python
# Semi-transparent trigger
pattern = torch.zeros((3, 32, 32), dtype=torch.uint8)
pattern[:, -5:, -5:] = 255
weight = torch.zeros((3, 32, 32), dtype=torch.float32)
weight[:, -5:, -5:] = 0.2  # 20% opacity

blended = core.Blended(
    train_dataset=trainset,
    test_dataset=testset,
    model=core.models.ResNet(18),
    loss=nn.CrossEntropyLoss(),
    y_target=1,
    poisoned_rate=0.1,
    pattern=pattern,
    weight=weight,
    schedule=schedule
)
```

#### WaNet Attack

WaNet uses warping-based triggers for imperceptible backdoors.

**Usage Example:**
```python
wanet = core.WaNet(
    train_dataset=trainset,
    test_dataset=testset,
    model=core.models.ResNet(18),
    loss=nn.CrossEntropyLoss(),
    y_target=0,
    poisoned_rate=0.1,
    # WaNet specific parameters
    noise_grid_size=8,
    noise_magnitude=0.2,
    schedule=schedule
)
```

## Defense Methods

### Available Defenses

| Defense Type | Methods | Description |
|-------------|---------|-------------|
| **Pre-processing** | AutoEncoder, ShrinkPad, REFINE | Input transformation |
| **Model Repair** | FineTuning, Pruning, MCR, NAD | Modify trained models |
| **Poison Suppression** | ABL | Robust training |
| **Detection** | SCALE-UP, IBD-PSC | Identify backdoor samples |
| **Dataset Purification** | FLARE | Clean poisoned datasets |

### Detailed Defense Usage

#### ShrinkPad Defense

ShrinkPad resizes inputs to remove corner-positioned triggers.

**Usage:**
```python
import core

# Load poisoned model
model = core.models.ResNet(18)
model.load_state_dict(torch.load('path/to/poisoned_model.pth'))

# Configure defense
shrinkpad = core.ShrinkPad(
    model=model,
    dataset=testset,
    size_map=32,  # Resize dimension
    pad=4,        # Padding size
    schedule={'batch_size': 128, 'device': 'cuda'}
)

# Evaluate defense
clean_acc, attack_success_rate = shrinkpad.test()
print(f"Clean Accuracy: {clean_acc:.2%}")
print(f"Attack Success Rate: {attack_success_rate:.2%}")
```

#### Fine-Tuning Defense

Fine-tuning on clean data to remove backdoor behavior.

**Usage:**
```python
finetuning = core.FineTuning(
    model=poisoned_model,
    dataset=clean_dataset,
    schedule={
        'epochs': 20,
        'lr': 0.01,
        'batch_size': 128
    }
)

# Repair model
repaired_model = finetuning.repair()
```

#### ABL (Anti-Backdoor Learning)

Train clean models on poisoned data by isolating backdoor samples.

**Usage:**
```python
abl = core.ABL(
    model=core.models.ResNet(18),
    loss=nn.CrossEntropyLoss(),
    poisoned_dataset=poisoned_trainset,
    poisoned_test_dataset=poisoned_testset,
    clean_test_dataset=clean_testset,
    target_label=1,
    schedule=schedule
)

# Train with ABL
clean_model = abl.train()
```

## Dataset Preparation

### Supported Datasets
- CIFAR-10/100
- ImageNet/ImageNet50
- GTSRB (German Traffic Sign Recognition)
- Custom datasets via `DatasetFolder`

### CIFAR-10 Setup

1. **Download Dataset**
```bash
wget https://www.cs.toronto.edu/~kriz/cifar-10-python.tar.gz
tar -xzf cifar-10-python.tar.gz
```

2. **Organize Structure**
```
data/
└── cifar10/
    ├── train/
    │   ├── airplane/
    │   │   ├── 0001.png
    │   │   └── ...
    │   ├── automobile/
    │   └── ...
    └── test/
        ├── airplane/
        ├── automobile/
        └── ...
```

3. **Convert to Image Format** (if needed)
```python
import pickle
import numpy as np
from PIL import Image
import os

def unpickle(file):
    with open(file, 'rb') as fo:
        dict = pickle.load(fo, encoding='bytes')
    return dict

# Convert CIFAR-10 batch files to images
classes = ['airplane', 'automobile', 'bird', 'cat', 'deer',
           'dog', 'frog', 'horse', 'ship', 'truck']

for batch_num in range(1, 6):
    batch = unpickle(f'cifar-10-batches-py/data_batch_{batch_num}')
    for i, (image, label) in enumerate(zip(batch[b'data'], batch[b'labels'])):
        image = image.reshape(3, 32, 32).transpose(1, 2, 0)
        class_name = classes[label]
        os.makedirs(f'data/cifar10/train/{class_name}', exist_ok=True)
        Image.fromarray(image).save(
            f'data/cifar10/train/{class_name}/{batch_num}_{i:04d}.png'
        )
```

### Custom Dataset Usage

```python
from torchvision.datasets import DatasetFolder
from torchvision.transforms import Compose, ToTensor, Normalize

# Define custom dataset loader
def custom_loader(path):
    # Your custom loading logic
    return image

transform = Compose([
    ToTensor(),
    Normalize(mean=[0.485, 0.456, 0.406], std=[0.229, 0.224, 0.225])
])

custom_dataset = DatasetFolder(
    root='path/to/your/dataset',
    loader=custom_loader,
    extensions=('jpg', 'png'),
    transform=transform
)

# Use with attacks
attack = core.BadNets(
    train_dataset=custom_dataset,
    # ... other parameters
)
```

## Advanced Usage

### Multi-GPU Training

```python
# Configure multi-GPU in schedule
schedule = {
    'device': 'cuda',
    'CUDA_VISIBLE_DEVICES': '0,1,2,3',
    'use_data_parallel': True,
    # ... other parameters
}

attack = core.BadNets(
    # ... parameters
    schedule=schedule
)
```

### Custom Model Architectures

```python
# Use your own model
class CustomModel(nn.Module):
    def __init__(self, num_classes=10):
        super().__init__()
        # Your architecture

    def forward(self, x):
        # Forward pass
        return x

model = CustomModel(num_classes=10)
attack = core.BadNets(
    model=model,
    # ... other parameters
)
```

### Combining Multiple Defenses

```python
# Sequential defense pipeline
def defense_pipeline(poisoned_model, dataset):
    # Step 1: Pre-processing defense
    shrinkpad = core.ShrinkPad(model=poisoned_model, dataset=dataset)
    preprocessed_data = shrinkpad.preprocess()

    # Step 2: Model repair
    finetuning = core.FineTuning(
        model=poisoned_model,
        dataset=preprocessed_data
    )
    repaired_model = finetuning.repair()

    # Step 3: Evaluation
    return evaluate_model(repaired_model, dataset)
```

### Experiment Tracking

```python
import json
from datetime import datetime

class ExperimentTracker:
    def __init__(self, name):
        self.name = name
        self.results = {}

    def log_attack(self, attack_name, metrics):
        self.results[attack_name] = {
            'timestamp': datetime.now().isoformat(),
            'metrics': metrics
        }

    def save(self, path='experiments.json'):
        with open(path, 'w') as f:
            json.dump(self.results, f, indent=2)

# Usage
tracker = ExperimentTracker('backdoor_experiments')
tracker.log_attack('BadNets', {
    'clean_acc': 0.92,
    'attack_success_rate': 0.98,
    'poisoned_rate': 0.05
})
tracker.save()
```

## Visualization Tools

### Trigger Visualization

```python
import matplotlib.pyplot as plt
import numpy as np

def visualize_trigger(pattern, weight, save_path='trigger.png'):
    """Visualize backdoor trigger pattern"""
    fig, axes = plt.subplots(1, 3, figsize=(12, 4))

    # Original pattern
    axes[0].imshow(pattern.permute(1, 2, 0).numpy())
    axes[0].set_title('Trigger Pattern')
    axes[0].axis('off')

    # Weight mask
    axes[1].imshow(weight.mean(0).numpy(), cmap='gray')
    axes[1].set_title('Weight Mask')
    axes[1].axis('off')

    # Applied trigger
    sample_image = torch.rand(3, 32, 32)
    poisoned = sample_image * (1 - weight) + pattern * weight
    axes[2].imshow(poisoned.permute(1, 2, 0).numpy())
    axes[2].set_title('Poisoned Sample')
    axes[2].axis('off')

    plt.tight_layout()
    plt.savefig(save_path, dpi=150, bbox_inches='tight')
    plt.show()

# Use with your trigger
visualize_trigger(pattern, weight)
```

### Training Progress Visualization

```python
def plot_training_curves(log_path):
    """Plot training curves from log file"""
    import re

    epochs, clean_acc, asr = [], [], []

    with open(log_path, 'r') as f:
        for line in f:
            if 'Epoch' in line:
                match = re.search(r'Epoch (\d+)', line)
                if match:
                    epochs.append(int(match.group(1)))
            if 'Clean Acc' in line:
                match = re.search(r'Clean Acc: ([\d.]+)', line)
                if match:
                    clean_acc.append(float(match.group(1)))
            if 'ASR' in line:
                match = re.search(r'ASR: ([\d.]+)', line)
                if match:
                    asr.append(float(match.group(1)))

    plt.figure(figsize=(10, 6))
    plt.plot(epochs, clean_acc, label='Clean Accuracy', marker='o')
    plt.plot(epochs, asr, label='Attack Success Rate', marker='s')
    plt.xlabel('Epoch')
    plt.ylabel('Accuracy')
    plt.title('Training Progress')
    plt.legend()
    plt.grid(True, alpha=0.3)
    plt.savefig('training_curves.png', dpi=150, bbox_inches='tight')
    plt.show()
```

### Confusion Matrix Analysis

```python
from sklearn.metrics import confusion_matrix
import seaborn as sns

def plot_confusion_matrix(model, dataset, device='cuda'):
    """Generate confusion matrix for model predictions"""
    model.eval()
    all_preds, all_labels = [], []

    loader = torch.utils.data.DataLoader(
        dataset, batch_size=128, shuffle=False
    )

    with torch.no_grad():
        for inputs, labels in loader:
            inputs, labels = inputs.to(device), labels.to(device)
            outputs = model(inputs)
            _, preds = torch.max(outputs, 1)
            all_preds.extend(preds.cpu().numpy())
            all_labels.extend(labels.cpu().numpy())

    cm = confusion_matrix(all_labels, all_preds)

    plt.figure(figsize=(10, 8))
    sns.heatmap(cm, annot=True, fmt='d', cmap='Blues')
    plt.xlabel('Predicted')
    plt.ylabel('Actual')
    plt.title('Confusion Matrix')
    plt.savefig('confusion_matrix.png', dpi=150, bbox_inches='tight')
    plt.show()
```

## Troubleshooting

### Common Issues and Solutions

#### CUDA Out of Memory
```python
# Solution 1: Reduce batch size
schedule['batch_size'] = 32  # Reduce from 128

# Solution 2: Use gradient accumulation
schedule['gradient_accumulation_steps'] = 4

# Solution 3: Use mixed precision training
schedule['use_amp'] = True
```

#### Slow Training Speed
```python
# Increase number of workers
schedule['num_workers'] = 8

# Enable pin memory
schedule['pin_memory'] = True

# Use persistent workers
schedule['persistent_workers'] = True
```

#### Poor Attack Performance
```python
# Adjust poisoning rate
poisoned_rate = 0.1  # Increase from 0.05

# Modify trigger visibility
weight[:, -5:, -5:] = 1.0  # Increase from 0.5

# Change learning rate schedule
schedule['lr_decay_epoch'] = [50, 100, 150]
```

### Debug Mode

```python
# Enable debug logging
import logging

logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('debug.log'),
        logging.StreamHandler()
    ]
)

# Add checkpoints for debugging
def debug_checkpoint(model, data, step):
    torch.save({
        'model_state': model.state_dict(),
        'data_sample': data[:10],
        'step': step
    }, f'debug_checkpoint_{step}.pth')
```

## Contributing

### How to Add a New Attack

1. **Create Attack Class** in `core/attacks/YourAttack.py`:
```python
from .base import Base

class YourAttack(Base):
    def __init__(self, train_dataset, test_dataset, model, loss, **kwargs):
        super().__init__(train_dataset, test_dataset, model, loss, **kwargs)
        # Your initialization

    def get_poisoned_dataset(self):
        # Return poisoned dataset
        pass

    def get_model(self):
        # Return trained model
        pass
```

2. **Add to `__init__.py`**:
```python
from .YourAttack import YourAttack
```

3. **Create Test Script** in `tests/test_YourAttack.py`

4. **Submit Pull Request** with:
   - Implementation code
   - Test script
   - Documentation
   - Performance results

### Code Style Guidelines

- Follow PEP 8
- Add docstrings to all functions
- Include type hints where appropriate
- Write unit tests for new features

## Additional Resources

### Papers and References
- [BackdoorBox Paper (ICLR 2023)](https://www.researchgate.net/publication/359439455_BackdoorBox_A_Python_Toolbox_for_Backdoor_Learning)
- [Backdoor Learning Survey](https://arxiv.org/abs/2007.08745)

### Community
- GitHub Issues: [Report bugs or request features](https://github.com/THUYimingLi/BackdoorBox/issues)
- Discussions: [Ask questions and share ideas](https://github.com/THUYimingLi/BackdoorBox/discussions)

### Citation
If you use BackdoorBox in your research, please cite:
```bibtex
@inproceedings{li2023backdoorbox,
  title={BackdoorBox: A Python Toolbox for Backdoor Learning},
  author={Li, Yiming and Ya, Mengxi and Bai, Yang and Jiang, Yong and Xia, Shu-Tao},
  booktitle={ICLR Workshop},
  year={2023}
}
```

## License

BackdoorBox is released under the GPL-3.0 License. See [LICENSE](LICENSE) file for details.

---

**Note**: This toolbox is intended for research and educational purposes only. Users are responsible for ensuring their use complies with applicable laws and ethical guidelines.