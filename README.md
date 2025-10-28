# 🌸 K-Nearest Neighbors (KNN) Classification on Iris Dataset

## 📘 Project Overview
This project demonstrates the implementation of the **K-Nearest Neighbors (KNN)** algorithm to classify species of the **Iris flower dataset** based on their sepal and petal measurements.

The KNN algorithm classifies a data point based on the **majority vote** of its *K nearest neighbors* in the feature space.  
It is a **non-parametric**, **instance-based** learning method widely used for pattern recognition and classification problems.

---

## 📊 Dataset Description
The dataset used is the well-known **Iris dataset**, which contains measurements of 150 iris flowers belonging to three species.

| Feature | Description |
|----------|--------------|
| **SepalLengthCm** | Length of the sepal in cm |
| **SepalWidthCm** | Width of the sepal in cm |
| **PetalLengthCm** | Length of the petal in cm |
| **PetalWidthCm** | Width of the petal in cm |
| **Species** | Target class (Setosa, Versicolor, Virginica) |

📂 **Dataset Source:** [Iris Dataset – Kaggle](https://www.kaggle.com/datasets/uciml/iris)

---

## ⚙️ Project Workflow

### **1️⃣ Importing Libraries**
Imported essential Python libraries such as:
- `numpy` and `pandas` for data handling  
- `matplotlib` and `seaborn` for visualization  
- `sklearn` for model building and evaluation  

---

### **2️⃣ Data Preprocessing**
- Loaded the dataset using `pandas.read_csv()`.  
- Checked for missing or null values.  
- Encoded the categorical target (`Species`) using `LabelEncoder`.  
- Scaled numerical features using `StandardScaler` to normalize data.  
- Split the dataset into **training (80%)** and **testing (20%)** sets.

---

### **3️⃣ Model Building (KNN Classifier)**
- Implemented the model using `KNeighborsClassifier` from `sklearn.neighbors`.  
- Experimented with multiple values of **K (1 to 20)** to determine the optimal value using accuracy comparison.  
- Selected the K value that produced the **highest accuracy**.  

---

### **4️⃣ Model Evaluation**
Evaluated model performance using:
- **Accuracy Score**  
- **Confusion Matrix**  
- **Classification Report (Precision, Recall, F1-score)**  

Visualized:
- Accuracy vs. K-value curve  
- Confusion Matrix Heatmap  

---

### **5️⃣ Decision Boundary Visualization**
Used only two features (`PetalLengthCm` and `PetalWidthCm`) for 2D visualization of decision boundaries.  
This provides an intuitive understanding of how KNN separates different flower species.

---
