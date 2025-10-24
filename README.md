# 📏 Learning About Standardization
*(This response is AI generated except dataset and images 🙂)*

---

## 📘 Overview
This mini project focuses on understanding **Standardization** — the process of scaling numerical data so that it has a **mean of 0** and a **standard deviation of 1**.  
It’s a key preprocessing step for algorithms that depend on **distance metrics** (like KNN, SVM) or **gradient-based optimization** (like Logistic Regression).

---

## ⚙️ Tools & Libraries
- **NumPy**  
- **Pandas**  
- **Matplotlib**  
- **Seaborn**  
- **Scikit-learn** → `StandardScaler`

---

## 🧠 Step-by-Step Understanding

1. **Loaded the dataset** (attached in repo).  
2. **Dropped irrelevant columns** → `id`, `gender`.  
3. Observed:
   - `Age` feature was in **10s**.  
   - `Salary` feature was in **1000s**.  
   These features were on **different scales**, which can bias certain models.
4. **Split data** into training and testing sets.  
5. Imported the scaler:  
   ```python
   from sklearn.preprocessing import StandardScaler
   scaler = StandardScaler()
Fitted scaler on x_train to learn mean and standard deviation.

Transformed the data and converted it back to a DataFrame (since output is NumPy array).

Compared results:

Before scaling: mean ≈ 37.7, std ≈ 10

After scaling: mean ≈ 0, std ≈ 1

## 📊 Visual Analysis

Before vs After Scaling:
The data’s shape remains the same — only the scale changes.
<img width="1012" height="451" alt="standarization1" src="https://github.com/user-attachments/assets/2e58fdca-8d67-467e-96b6-94e68224c2ee" />


KDE Plot:
Before scaling, features had very different spreads. After scaling, both follow a similar bell-shaped curve.
<img width="1018" height="470" alt="standarization2" src="https://github.com/user-attachments/assets/7f2b7614-be67-477f-a2b1-df2cfad266b8" />


Distribution Graphs:
Confirmed that scaling doesn’t distort the pattern — only adjusts feature magnitudes.
<img width="1018" height="470" alt="standarization3" src="https://github.com/user-attachments/assets/9d7eeeff-eed3-4480-ba83-4dac4b79b402" />

<img width="1001" height="470" alt="standarization4" src="https://github.com/user-attachments/assets/79a983ea-8875-4d0d-8361-8235a0b2d9b6" />


## 💬 Key Takeaway

Standardization does not change the distribution of data — it only rescales it.
This makes models more stable and ensures all features contribute equally to predictions.

## ✅ Improves performance of:

Logistic Regression

KNN

SVM

Gradient Descent-based models

🧩 Final Thought

This exercise helped me practically see how scaling impacts model training.
The plots made it clear that standardization keeps data structure same — it just levels the playing field for all features!
