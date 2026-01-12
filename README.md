# 🏠 House Price Prediction using Random Forest

## 📌 Overview

This project focuses on predicting **California house prices** using machine learning techniques, with a primary emphasis on the **Random Forest Regressor**. The project uses the **California Housing Dataset** provided by Scikit-learn and demonstrates an end-to-end regression workflow, from data preprocessing to model evaluation and saving the trained model.

In addition to Random Forest, a **Linear Regression** model is also implemented for baseline comparison.

---

## 📊 Dataset

* **Source:** California Housing Dataset (Scikit-learn)
* **Features include:**

  * Median Income
  * House Age
  * Average Number of Rooms
  * Average Number of Bedrooms
  * Population
  * Average Occupancy
  * Latitude & Longitude
* **Target Variable:** Median House Value

---

## 🧠 Models Implemented

1. **Linear Regression** – used as a baseline model
2. **Random Forest Regressor** – used for improved performance through ensemble learning

---

## ⚙️ Project Workflow

* Loaded and explored the California Housing dataset
* Performed data cleaning and preprocessing
* Applied **feature scaling** using `StandardScaler`
* Split data into **training and testing sets**
* Trained Linear Regression and Random Forest models
* Evaluated models using:

  * R² Score
  * Root Mean Squared Error (RMSE)
* Visualized **feature importance** for the Random Forest model
* Saved the trained Random Forest model using **Joblib**

---

## 📈 Results & Model Insights

### 🔹 Model Performance

* **Random Forest Regressor** achieved higher accuracy compared to Linear Regression.
* Performance was evaluated using:

  * **R² Score** – measures variance explained by the model
  * **RMSE (Root Mean Squared Error)** – measures prediction error magnitude

Overall, Random Forest demonstrated better generalization on unseen data, making it more suitable for this regression task.

### 🔹 Feature Importance (Random Forest)

The feature importance analysis shows that **Median Income (MedInc)** is the most influential factor in predicting house prices, followed by **Average Occupancy** and **Geographical features (Latitude & Longitude)**. This aligns well with real-world economic and location-based housing trends.

> Refer to the Feature Importance plot included in this repository for a visual breakdown.

### 🔹 Correlation Analysis

The correlation heatmap highlights:

* A strong positive correlation between **Median Income** and **Median House Value**
* High correlation between **Average Rooms** and **Average Bedrooms**
* Strong inverse relationship between **Latitude** and **Longitude**, reflecting California’s geography

> See the Correlation Heatmap image in the repository for details.

### 🔹 Data Visualization & EDA

Pair plots and distribution plots were used to understand:

* Feature distributions
* Outliers and skewness
* Relationships between predictors and the target variable

These visualizations helped guide feature understanding and model selection.

---

## 🛠️ Technologies Used

* Python
* NumPy
* Pandas
* Scikit-learn
* Matplotlib
* Seaborn
* Joblib

---

## 🚀 How to Run the Project

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/house-price-prediction.git
   ```
2. Navigate to the project directory:

   ```bash
   cd house-price-prediction
   ```
3. Install required dependencies:

   ```bash
   pip install -r requirements.txt
   ```
4. Run the Jupyter Notebook:

   ```bash
   House_Price_Prediction.ipynb
   ```

---

## 📁 Project Structure

```
├── House_Price_Prediction.ipynb
├── requirements.txt
├── README.md
```

> **Note:** The trained model file (`random_forest_model.pkl`) is not uploaded to GitHub due to size limitations. You can regenerate it by running the notebook.

---

## 🎯 Use Case

This project is well-suited for:

* **Resume / ATS-aligned machine learning projects**
* Beginners learning **regression and Random Forests**
* Understanding **EDA, feature importance, and model

---

## 👤 Author

**Tushar Sharma**

---

⭐ If you find this project useful, feel free to star the repository!
