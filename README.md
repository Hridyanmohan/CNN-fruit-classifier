# Image Classification using CNN (Mango vs Orange)

##  Project Overview

This project builds a **Convolutional Neural Network (CNN)** to classify images of **mango** and **orange**.
The focus is not only on accuracy but also on understanding how models behave with **small datasets**, including challenges like overfitting, bias, and prediction uncertainty.

---

##  Dataset Structure

```
dataset/
│── train/
│   ├── mango/
│   └── orange/
│
│── val/
│   ├── mango/
│   └── orange/
│
│── test/
```

---

##  Tech Stack

* Python
* TensorFlow / Keras
* NumPy
* OpenCV

---

##  Model Architecture

* Convolutional Layers (Feature Extraction)
* Max Pooling Layers (Dimensionality Reduction)
* Flatten Layer
* Fully Connected Dense Layers
* Output Layer (Sigmoid for Binary Classification)

---

##  Results

* Training Accuracy: ~75–80%
* Validation Accuracy: ~70–78%
* Tested on unseen images with confidence scores

---

##  Key Learnings

* Difference between **training, validation, and test data**
* Identified **overfitting and generalization issues**
* Observed **class bias** (model predicting one class more)
* Understood **confidence scores and decision thresholds**
* Importance of **data quality and dataset size**

---

##  Limitations

* Small dataset leads to unstable validation accuracy
* Model struggles with visually similar classes
* Limited generalization to real-world scenarios

---

##  Future Improvements

* Use transfer learning with models like MobileNetV2
* Apply data augmentation techniques
* Increase dataset size
* Build a web app (Streamlit) for real-time predictions

---

##  Sample Output

```
Orange  | Confidence: 0.97  
Mango  | Confidence: 0.49  
```

---

##  How to Run

```bash
# Clone the repository
git clone https://github.com/your-username/cnn-fruit-classifier.git

# Navigate to project folder
cd cnn-fruit-classifier

# Install dependencies
pip install -r requirements.txt

# Run training script
python train.py

# Run prediction
python predict.py
```

---

##  Conclusion

This project demonstrates a complete deep learning workflow and emphasizes understanding model behavior, limitations, and improvements rather than just achieving high accuracy.

---
