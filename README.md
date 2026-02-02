**Paddy Crop Disease Detection Using Machine Learning**

This project implements a machine learning–based image classification system to detect common paddy crop diseases from leaf images. The system helps in early identification of diseases such as Bacterial Blight, Brown Spot, and Leaf Smut, enabling timely intervention and improved crop management.

A MobileNetV3-Large deep learning model with transfer learning is used to achieve high accuracy while maintaining computational efficiency, making the solution suitable for real-world and mobile-based applications.

**🛠️ Technologies Used**

Programming Language: Python
Frameworks & Libraries: TensorFlow, Keras, NumPy, Pandas, Matplotlib, Seaborn
Model: MobileNetV3-Large (Transfer Learning)
Platform: Google Colab
Dataset: Paddy Doctor Dataset (Kaggle)

**⚙️ Implementation Steps**

**1️⃣ Dataset Acquisition**
Downloaded the Paddy Doctor dataset from Kaggle.
Dataset contains labeled images of healthy and diseased paddy leaves.
Images are organized into class-wise directories for supervised learning.

**2️⃣ Data Preprocessing**
Resized all images to 224 × 224 pixels.
Normalized pixel values for stable model training.
Applied data augmentation (rotation, flipping, zooming) to improve generalization.
Split dataset into training, validation, and test sets.

**3️⃣ Model Selection**
Selected MobileNetV3-Large for its:
   Lightweight architecture,
   High accuracy,
   Suitability for mobile and edge devices.
Loaded pretrained ImageNet weights to leverage transfer learning.

**4️⃣ Model Customization**
Froze base layers of MobileNetV3-Large to retain learned features.
Added custom Dense layers for disease classification.
Used Softmax activation for multi-class prediction.

**5️⃣ Model Training**
Compiled the model using:
   Adam optimizer,
   Sparse categorical cross-entropy loss.
Trained the model with early stopping to prevent overfitting.
Monitored training and validation accuracy during epochs.

**6️⃣ Model Evaluation**
Evaluated performance using:
  Accuracy,
  Precision,
  Recall,
  F1-Score.
Generated a confusion matrix to analyze classification results.
Identified misclassified samples for further analysis.

**7️⃣ Result Analysis**
Achieved reliable classification performance on unseen test data.
Demonstrated that transfer learning significantly improves accuracy even with limited training data.
Model is efficient enough for real-time and mobile deployment scenarios.

**Key Features**
1. Automated paddy leaf disease detection
2. Efficient and lightweight deep learning model
3. Accurate multi-class classification
4. Scalable and suitable for real-world agricultural applications
