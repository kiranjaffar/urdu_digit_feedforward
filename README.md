# Urdu Handwritten Digits (0-5) Recognition: Feedforward Neural Network

Lab 10 (Local Edition), Programming for AI (CS3703).
A feedforward neural network (MLP) built with PyTorch that classifies 28 x 28 images of handwritten Urdu digits 0 to 5.

**Author:** YOUR NAME (YOUR ROLL NUMBER)

## Results (fill these in from your notebook output)

| Metric | Value |
|--------|-------|
| Test accuracy | XX.XX % |
| Best validation accuracy | XX.XX % |
| Trainable parameters | 111,014 |

## Architecture

```
Input    : 784 neurons (28 x 28 image, flattened)
Hidden 1 : 128 neurons + ReLU
Hidden 2 :  64 neurons + ReLU
Hidden 3 :  32 neurons + ReLU
Output   :   6 neurons (digits 0-5, softmax inside the loss)
```

Training: SGD (lr = 0.01, momentum = 0.9), CrossEntropyLoss, 50 epochs, batch size 32, split 70 / 15 / 15.

## What I observed

Write 3 to 5 sentences: which digits were confused most, whether the model over-fitted, and what happened in the
1 vs 2 vs 3 hidden-layer experiment.

## How to run

```bash
# 1. create and activate a virtual environment
python -m venv venv
venv\Scripts\activate          # Windows
source venv/bin/activate       # macOS / Linux

# 2. install the libraries
pip install -r requirements.txt

# 3. put the dataset here:  data/urdu_digits_0_5/0 ... 5
# 4. open feedforward_urdu_digits.ipynb in VS Code and choose Run All
```

## Files

| File | Description |
|------|-------------|
| `feedforward_urdu_digits.ipynb` | Full lab notebook |
| `requirements.txt` | Python libraries needed |
| `outputs/urdu_digit_3layer_model.pth` | Trained weights (state_dict) |
| `outputs/training_history.json` | Loss, accuracy per epoch and final results |
| `outputs/training_curves.png` | Loss and accuracy plots |
| `outputs/confusion_matrix.png` | Test-set confusion matrix |
| `outputs/feedforward_trace.png` | One image travelling through the layers |

## Load the trained model

```python
import torch
# first copy the UrduDigitNet class definition from the notebook into your script

model = UrduDigitNet()
model.load_state_dict(torch.load("outputs/urdu_digit_3layer_model.pth", map_location="cpu"))
model.eval()
with torch.no_grad():
    digit = model(image_tensor).argmax(dim=1).item()   # image_tensor shape: (1, 784)
```
