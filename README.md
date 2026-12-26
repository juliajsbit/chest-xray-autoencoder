# Chest X-ray autoencoder

A small convolutional autoencoder that squeezes a 28 x 28 chest X-ray into 32 numbers and rebuilds it.
Data: ChestMNIST from the MedMNIST collection. Built with PyTorch.

## Results

| Method (32 numbers per image) | Test MSE |
|---|---|
| Autoencoder | 0.001332 |

- The autoencoder's test error is 36.5% lower than PCA with the same code size.
- Test error is only 0.67% higher than training error so there is no clear sign of overfitting.
- The worst rebuilt images are unusual X-rays: rotated, framed or oddly placed. The error could help flag badly taken images.

## Run

```bash
pip install -r requirements.txt
jupyter notebook chest_xray_autoencoder.ipynb
```
