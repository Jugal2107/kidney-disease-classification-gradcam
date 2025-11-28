# Kidney Disease Classification using ResNet and Grad-CAM (Explainable AI)

This project focuses on **kidney disease classification** using deep learning and **explainable AI techniques**.  
Two major components are implemented:

1. A **ResNet-based CNN model** for classifying kidney disease images  
2. **Grad-CAM** visualization to highlight important regions influencing the model’s prediction  

This project demonstrates my understanding of **medical image analysis**, **transfer learning**, and **explainable AI (XAI)**—a crucial component in modern medical AI research.

---

## 🎯 Objectives

- Classify kidney disease images using a deep CNN  
- Improve accuracy using **ResNet architecture**  
- Apply **Grad-CAM** to explain model predictions  
- Visualize heatmaps showing which parts of the image influenced the decision  
- Build a medically reliable and interpretable AI pipeline  

---

## 🧠 Model Architecture

### ✔️ **ResNet-based CNN**
- Implemented using **TensorFlow/Keras**
- Uses:
  - `Conv2D`, `BatchNormalization`, `MaxPooling2D`
  - Global Average Pooling
  - Fully connected layers
  - Softmax output layer
- Optimizer: **Adam**
- Loss Function: **Categorical Crossentropy**
- Metrics: **Accuracy**

### ✔️ **Explainable AI (XAI) using Grad-CAM**
- Generates heatmaps for model predictions  
- Shows which image regions influenced the classification  
- Helps validate whether the model focuses on medical-relevant features  

---

## 📂 Notebooks Included

- **`kdc-resnet.ipynb`**  
  > Model training and evaluation using CNN/ResNet architecture

- **`kdc-gradcam.ipynb`**  
  > Applying Grad-CAM to visualize important regions on kidney disease images

---

## 📊 Evaluation Metrics

The model evaluates performance using:

- Training & Validation Loss  
- Training & Validation Accuracy  
- Confusion Matrix  
- Classification Report  
- Grad-CAM heatmap overlays  


---

## 📂 Repository Structure

kidney-disease-classification-gradcam/
│── kdc-resnet.ipynb          
│── kdc-gradcam.ipynb         
│── README.md                 
│── requirements.txt          
└── results/           

▶️ How to Run

Step 1: Clone the repository       
git clone https://github.com/Jugal2107/kidney-disease-classification-gradcam.git
cd kidney-disease-classification-gradcam

Step 2: Install dependencies
pip install -r requirements.txt

Step 3: Run the notebooks
jupyter notebook


📦 Requirements

tensorflow
numpy
pandas
matplotlib
seaborn
opencv-python
scikit-learn


🔍 Explainable AI (Grad-CAM)

Grad-CAM provides:

- Class activation heatmaps

- Highlights important image regions

- Helps understand why the model predicted a class

- Essential for medical AI transparency

🔮 Future Improvements

- Add more XAI methods such as LIME or Integrated Gradients

- Train using Transfer Learning (ResNet50, DenseNet121, EfficientNet)

- Add web app deployment (Streamlit / Flask)

- Expand dataset for more robust evaluation

📚 Research & Medical Relevance

This project demonstrates:

- Kidney disease detection using deep learning

- Application of explainable AI to medical imaging

- Transparent model interpretation using Grad-CAM

- Strong understanding of CNNs and model evaluation

