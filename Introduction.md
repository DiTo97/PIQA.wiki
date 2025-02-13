The **Rf-PIQA** toolkit is designed for researchers and practitioners working on image quality assessment for panoramic images. It provides:

- A dual-branch reference model based on the [Swin-v2](https://arxiv.org/abs/2111.09883) architecture.
- A single-branch student model that is trained via knowledge distillation from the teacher.
- 2 head options: a simple regression head and a PIVEN head for prediction intervals.
- A training runner using modern libraries such as PyTorch Lightning and Transformers for distributed and efficient training.

The single-branch student model stems from the consequence that the constituents of a panoramic image are seldom present (think of taking a panorama with a smartphone), so that being able to assess their quality becomes a necessity for downstream software.

## repository structure

Below is an overview of the repository structure along with brief descriptions of each module and script:

```shell
Rf-PIQA/
├── README.md                 # Project overview.
├── configs/                  # Configuration files for training and evaluation.
├── src/
│   ├── Rf_PIQA/              # Rf-PIQA package.
│   ├── __init__.py
│   ├── datasets/             # Utilities for datasets loading.
│   ├── nn/
│   │   ├── common/           # Common utilities to all PyTorch modules.
│   │   ├── heads/            # PIVEN and point estimate regression heads.
│   │   ├── losses/           # Implementation of specific losses for custom heads (e.g., PIVEN).
│   │   ├── student/          # Full student (reference-free) PyTorch module implementation.
│   │   └── teacher/          # Full teacher (reference) PyTorch module implementation.
│   └── training/             # Utilities for training the teacher or distilling the student.
└── scripts/
    ├── training_teacher.py   # Script to train the teacher model.
    ├── training_student.py   # Script to perform teacher–student distillation.
    └── evaluation.py         # Script to evaluate a trained student model.
```

Each folder is self-contained and modular, enabling easy integration, testing, and extension.
