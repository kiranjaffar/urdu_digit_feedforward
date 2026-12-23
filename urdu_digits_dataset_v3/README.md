# Urdu Handwritten Digits Dataset (0-9)

## Overview
A collection of 64x64 grayscale images representing handwritten-style Urdu numerals (۰-۹). The idea for this dataset was inspired by the classic MNIST dataset, adapted here for the Urdu numeral system.

## Dataset Statistics
- **Classes:** 10 (Urdu digits ۰ through ۹, mapped to labels 0-9)
- **Base images:** 500 (50 per class)
- **Total images after augmentation:** 5,500
- **Image size:** 64x64 pixels, grayscale (white digit on black background, MNIST convention)
- **Train / Test split:** 4,680 / 820 (85% / 15%, stratified by class)

## Folder Structure
```
urdu_digits_dataset/
├── base/          # 500 base images, by class folder
├── images/         # All 5,500 images (base + augmented), by class folder
├── train/           # 4,680 training images, by class folder
├── test/            # 820 test images, by class folder
├── labels.csv         # filename, label for all 5,500 images
├── train_labels.csv
├── test_labels.csv
└── README.md
```

Each class folder is named `0` to `9`, corresponding to the Urdu digit:

| Label | Urdu Digit |
|-------|-----------|
| 0 | ۰ |
| 1 | ۱ |
| 2 | ۲ |
| 3 | ۳ |
| 4 | ۴ |
| 5 | ۵ |
| 6 | ۶ |
| 7 | ۷ |
| 8 | ۸ |
| 9 | ۹ |

## Augmentation Details
Each of the 500 base images was expanded into 10 additional variants using:
- Random rotation (±12°), scaling (90–110%), and translation
- Elastic distortion (deformation field, applied probabilistically)
- Mild morphological dilation/erosion (stroke thickness variation)
- Gaussian noise injection

## Intended Use
Digit classification / OCR research for Urdu script, benchmarking simple neural networks and CNNs, and as a teaching dataset analogous to MNIST for students working with non-Latin scripts.

## License
Released under **CC0 (Public Domain)** for educational and research use.

## Author
Muhammad Hammad — Final Year Software Engineering Student, Department of Computer Science, University of Karachi.
