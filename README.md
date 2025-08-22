# 🍷 Wine Quality Prediction

This project predicts the quality of red wine using machine learning techniques. The dataset used is **Wine Quality Data** (red wine), and the model is trained using a **Random Forest Classifier** to classify wines as "Good" or "Not Good" based on their physicochemical properties.

---

## 📂 Project Structure
- **Wine_Quality_Prediction.ipynb** → Main notebook containing code for data exploration, visualization, and model building.  
- **winequality-red.csv** → Dataset containing physicochemical tests of red wine and their quality rating.  

---

## 📊 Dataset
- **Source**: UCI Machine Learning Repository – Wine Quality Data Set.  
- **Features**:
  - Fixed acidity  
  - Volatile acidity  
  - Citric acid  
  - Residual sugar  
  - Chlorides  
  - Free sulfur dioxide  
  - Total sulfur dioxide  
  - Density  
  - pH  
  - Sulphates  
  - Alcohol  
- **Target**:
  - `quality` (Integer score from 0–10, later converted into **binary classification**: `Good (≥7)` vs. `Not Good (<7)`).

---

## 🔎 Exploratory Data Analysis
- **Distribution of wine quality scores** using count plots.  
- **Feature relationships** (e.g., volatile acidity vs. quality, citric acid vs. quality).  
- **Correlation heatmap** to visualize dependencies among features.  

---

## 🤖 Model Building
- **Algorithm used**: Random Forest Classifier  
- **Steps**:
  1. Data preprocessing (dropping target column, label binarization).  
  2. Train-test split (80:20).  
  3. Training Random Forest Classifier.  
  4. Evaluating model accuracy.  

---

## 📈 Results
- **Output**: Binary classification of wine quality.  
- **Metric**: Accuracy Score (printed after evaluation).  
- Typically, Random Forest achieves **~85%+ accuracy** on this dataset.  

---

## 🚀 How to Run
1. Clone the repository  
   ```bash
   git clone https://github.com/your-username/wine-quality-prediction.git
   cd wine-quality-prediction
   ```
2. Install dependencies  
   ```bash
   pip install -r requirements.txt
   ```
3. Run the Jupyter Notebook  
   ```bash
   jupyter notebook Wine_Quality_Prediction.ipynb
   ```

---

## 📦 Requirements
- Python 3.9+  
- numpy  
- pandas  
- matplotlib  
- seaborn  
- scikit-learn  

Install all at once:
```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

---

## 📝 Future Improvements
- Try other classifiers (Logistic Regression, XGBoost, SVM).  
- Hyperparameter tuning of Random Forest for better accuracy.  
- Extend to multi-class classification (predict actual quality scores instead of binary).  
- Build a simple web app (e.g., Streamlit/Flask) for predictions.  

---

## 🙌 Acknowledgements
- Dataset: [UCI Machine Learning Repository – Wine Quality](https://archive.ics.uci.edu/ml/datasets/wine+quality)  
- Developed with ❤️ using Python and Scikit-learn.  
