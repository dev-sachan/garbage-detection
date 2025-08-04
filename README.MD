Here's a **complete and clean `README.md`** file for your **Garbage Classifier CNN project**, based on your repo and code structure. You can **copy-paste** this directly into a new file named `README.md` inside the `trashnet/` folder.

---

```markdown
# 🗑️ Garbage Classifier using CNN

A deep learning-based image classification system to categorize garbage images as **recyclable** or **trash** using Convolutional Neural Networks (CNN) built with PyTorch.

---

## 📂 Project Structure

```

trashnet/
├── dataset-original.zip           # Original image dataset
├── dataset-resized.zip            # Resized image dataset (128x128)
├── constants.py                   # Global constants
├── resize.py                      # Script to resize and prepare data
├── model.ipynb                    # Notebook with training & evaluation
├── garbage\_classifier.pth         # Trained PyTorch model
├── explanation.text               # Detailed explanations
├── README.md                      # This file

````

---

## 🧠 Model Architecture

```python
GarbageClassifierCNN(
  Conv2d(3 → 16) → ReLU → MaxPool2d
  Conv2d(16 → 32) → ReLU → MaxPool2d
  Conv2d(32 → 64) → ReLU → MaxPool2d
  Flatten → Linear(16384 → 128) → ReLU → Linear(128 → 2)
)
````

* **Input Size:** 128x128 RGB images
* **Output Classes:** `['recyclable', 'trash']`

---

## 🔧 Dataset & Preprocessing

* **Image Size:** 128x128 (resized)
* **Transforms:**

  * `Resize`
  * `ToTensor`
  * `Normalize(mean=0.5, std=0.5)`
* **Train/Test Split:** 80% train, 20% test

---

## 🚀 Training

* **Framework:** PyTorch
* **Loss:** CrossEntropyLoss
* **Optimizer:** Adam (lr = 0.001)
* **Scheduler:** StepLR (step=5, gamma=0.5)
* **Epochs:** 10
* **Accuracy Achieved:** \~70% on test data

Training done using `model.ipynb`.

---

## 🧪 Evaluation

```python
evaluate(model, test_loader, device='cpu')
```

* Evaluates accuracy on unseen test data.
* Produces accuracy percentage for classification.

---

## 📷 Inference

You can predict a single image using:

```python
predict_image("trash62.jpg", model, class_names=['recyclable', 'trash'])
```

* Loads image, applies same transforms, and returns predicted class.

---

## 📌 Highlights

* ⚙️ Custom CNN built from scratch (not transfer learning)
* 📁 Compact model saved as `.pth`
* 🧼 Clean dataset pipeline with preprocessing and resizing scripts
* ✅ Tested with unseen garbage images





