# **Laptop Price Prediction Using Machine Learning**

## **1. Project Overview**

This project predicts laptop prices based on their technical specifications using multiple machine learning algorithms. The aim is to understand which hardware and software features most influence price and to build an accurate prediction model for real-world use.

---

## **2. Dataset Description**

The dataset contains the following columns:

* **Company** – Laptop manufacturer
* **TypeName** – Laptop category (Ultrabook, Notebook, Gaming, etc.)
* **Inches** – Screen size
* **ScreenResolution** – Display resolution
* **Cpu** – Processor details
* **Ram** – Memory capacity
* **Memory** – Storage type and size
* **Gpu** – Graphics processor
* **OpSys** – Operating system
* **Weight** – Laptop weight
* **Price** – Target variable

---

## **3. Tools & Technologies**

* Python
* Jupyter Notebook
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-Learn

---

## **4. Methods Followed**

* Data Cleaning
* Exploratory Data Analysis (EDA)
* Feature Engineering
* Encoding & Scaling
* Model Training
* Model Evaluation (R² Score, MAE)

---

## **5. Model Performance**

| Model                                   | R² Score | MAE          |
| --------------------------------------- | -------- | ------------ |
| Linear Regression                       | 0.74     | 13186.13     |
| Ridge Regression                        | 0.76     | 13077.78     |
| Lasso Regression                        | 0.74     | 13185.98     |
| K-Nearest Neighbors (KNN)               | 0.65     | 14054.49     |
| Decision Tree Regressor                 | 0.70     | 12614.99     |
| Support Vector Machine (SVM Regression) | 0.63     | 13955.45     |
| **Random Forest Regressor**             | **0.80** | **10782.88** |

### **Final Model**

Random Forest gave the highest R² score and the lowest MAE; therefore, it was selected as the final model.

---

## **6. Installation**

```
pip install numpy pandas matplotlib seaborn scikit-learn
```

---

## **7. How to Run the Project**

1. Clone/download the repository
2. Open the Jupyter Notebook file (`.ipynb`)
3. Run all cells sequentially
4. The notebook will perform cleaning, EDA, training, and prediction

---

## **8. Project Structure**

```
|-- Laptop_Price_Prediction.ipynb
|-- laptop_price.csv
|-- README.md
|-- Descriptive Summary Report
```

---

## **9. Future Work**

* Deploy model using Streamlit or Flask
* Power BI Dashboard 
* Hyperparameter tuning for improved accuracy
* Add a user interface for price prediction

---

## **10. Conclusion**

The project successfully predicts laptop prices using machine learning. Random Forest performed the best among all models, demonstrating strong predictive ability and generalization. This model can be expanded and deployed for practical use in e-commerce, retail analysis, and consumer decision-making.

---

