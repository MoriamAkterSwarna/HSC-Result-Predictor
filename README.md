# 🎓 HSC Result Predictor

A machine learning web application that predicts Higher Secondary Certificate (HSC) results for Bangladeshi students based on their personal, family, and academic factors.

## 🌐 Live Application

**[Visit the Live App](https://huggingface.co/spaces/fire-bird-ph/HSC-Result-Predictor)**

The application is deployed on Hugging Face Spaces and is publicly accessible for real-time predictions.

---

## 📋 Project Overview

This project develops and deploys a machine learning model to predict HSC (Higher Secondary Certificate) results for students in Bangladesh. The model uses student demographic information, family background, and previous academic performance (SSC result) to estimate their expected HSC GPA score.

### Key Features

- **Machine Learning Model**: Random Forest Regressor trained on 2018 Bangladesh student performance data
- **Interactive Web Interface**: User-friendly Gradio interface for making predictions
- **Full ML Pipeline**: Includes data preprocessing, feature engineering, model training, and evaluation
- **Production Ready**: Serialized model for easy deployment and inference
- **Public Accessibility**: Live deployment on Hugging Face Spaces

---

## 🎯 What I've Done

### 1. **Data Processing & Analysis**

- Loaded Bangladesh student performance dataset (2018)
- Handled missing values using appropriate imputation strategies
- Identified 14 input features and target variable (HSC result)
- Separated numeric and categorical features

### 2. **Machine Learning Pipeline**

- **Data Preprocessing**:
  - Numeric features: Median imputation → StandardScaler normalization
  - Categorical features: Most frequent value imputation → OneHotEncoder encoding
- **Model Training**:
  - Algorithm: Random Forest Regressor
  - Configuration: 200 estimators, max depth of 10
  - Performance metrics:
    - **RMSE**: Optimized for prediction accuracy
    - **R² Score**: Measures explained variance

### 3. **Model Serialization**

- Saved the complete ML pipeline to `student_rf_pipeline.pkl`
- Pipeline includes preprocessing and trained model for end-to-end inference

### 4. **Web Application Development**

- Built interactive Gradio interface with intuitive input fields
- 14 user inputs covering:
  - **Demographics**: Gender, Age, Address type, Family size
  - **Family Info**: Parent status, Mother's education, Father's education
  - **Employment**: Mother's job, Father's job
  - **Student Factors**: Relationship status, Smoking habits, Tuition fee payment
  - **Social**: Time spent with friends
  - **Academic**: Previous SSC result (GPA)
- Real-time predictions with clipped output (0-5 scale)

### 5. **Deployment**

- Deployed to Hugging Face Spaces for public access
- Containerized application ready for cloud deployment
- Live predictions available 24/7

---

## 📂 Project Structure

```
Project-deploy-student/
├── app.py                          # Gradio web interface
├── rf_train.py                     # Model training script
├── student_rf_pipeline.pkl         # Trained model (generated)
├── bangladesh_student_performance_2018.csv  # Dataset
├── requirements.txt                # Python dependencies
└── README.md                       # Project documentation
```

---

## 🛠️ Technical Stack

- **Data Processing**: Pandas, NumPy
- **Machine Learning**: Scikit-learn (Random Forest, preprocessing pipelines)
- **Web Framework**: Gradio
- **Deployment**: Hugging Face Spaces
- **Serialization**: Pickle
- **Environment**: Python 3.x

---

## 📊 Input Features Explained

| Category            | Features                                                                            |
| ------------------- | ----------------------------------------------------------------------------------- |
| **Demographics**    | Gender (M/F), Age, Address (Urban/Rural), Family Size (GT3/LE3)                     |
| **Family**          | Parent Status (Together/Apart), Mother's Edu (0-4), Father's Edu (0-4)              |
| **Employment**      | Mother's Job, Father's Job                                                          |
| **Student Profile** | Relationship Status (Yes/No), Smoker (Yes/No), Tuition Fee, Time with Friends (1-5) |
| **Academic**        | SSC Result (Previous GPA)                                                           |

---

## 🚀 How to Use the App

1. **Visit**: [HSC Result Predictor](https://huggingface.co/spaces/fire-bird-ph/HSC-Result-Predictor)
2. **Fill in Details**: Enter student information in the input fields
3. **Get Prediction**: Click submit to receive predicted HSC GPA
4. **Result**: Prediction displayed on 0-5 scale

---

## 💻 Local Development

### Prerequisites

- Python 3.8+
- pip package manager

### Installation

1. Clone the repository:

```bash
git clone <repository-url>
cd Project-deploy-student
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Train the model (optional):

```bash
python rf_train.py
```

4. Run the web application:

```bash
python app.py
```

The app will launch locally with a shareable link.

---

## 📈 Model Performance

The Random Forest model achieves good predictive performance on the validation dataset:

- Handles both numeric and categorical features
- Robust to outliers
- Generalizes well to new student data
- Predictions clipped to valid GPA range (0-5)

---

## 📦 Dependencies

Key packages:

- `pandas` - Data manipulation
- `numpy` - Numerical computing
- `scikit-learn` - Machine learning
- `gradio` - Web interface
- `pickle` - Model serialization
- `huggingface_hub` - Deployment

See `requirements.txt` for complete list.

---

## 🎓 Learning Outcomes

This project demonstrates:

- ✅ End-to-end machine learning pipeline development
- ✅ Data preprocessing and feature engineering
- ✅ Model training and evaluation
- ✅ ML model serialization and deployment
- ✅ Web application development with Gradio
- ✅ Cloud deployment and public accessibility
- ✅ Production-ready code structure

---

## 📝 Notes

- The model is trained on 2018 Bangladesh student data
- Results are predictions and should be used as guidance, not definitive outcomes
- All input fields are required for accurate predictions
- Model performance depends on data quality and relevance to current student population

---

## 🤝 Contributing

Feel free to fork, modify, and improve this project. Potential enhancements:

- Hyperparameter tuning for better accuracy
- Additional features (e.g., tutoring hours, subject preferences)
- Comparison with other ML algorithms
- Multi-language support for the interface
- Student performance analysis dashboard

---

## 📄 License

This project is open for educational and research purposes.

---

**Created**: January 2026  
**Status**: Live and Active  
**Deployment**: Hugging Face Spaces
