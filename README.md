# 💻 Laptop Price Predictor

An end-to-end machine learning web application that estimates laptop prices based on hardware specifications and brand configurations. Built using **Scikit-Learn** and deployed via **Streamlit**.

🔗 **Live Demo:** [Laptop Price Predictor](https://laptop-price-predictor-t3htrcn8zv9uestmup3fk6.streamlit.app) *(Update with your custom link if changed)*

---

## 📌 Features

- **Interactive UI:** Select hardware specifications through dropdowns and sliders.
- **Configurable Attributes:**
  - Brand (Apple, Dell, HP, Lenovo, Asus, etc.)
  - Type (Ultrabook, Gaming, Notebook, Netbook, etc.)
  - RAM & Storage configurations (HDD, SSD)
  - Display attributes: Screen size, resolution, IPS panel, Touchscreen
  - CPU & GPU specifications
  - Operating System
- **Real-time Inference:** Preprocessed through an end-to-end Scikit-Learn `Pipeline` for instant price estimation.

---

## 🛠️ Tech Stack

- **Frontend / Framework:** Streamlit
- **Machine Learning & Data Processing:** Pandas, NumPy, Scikit-Learn
- **Serialization:** Pickle
- **Deployment:** Streamlit Community Cloud

---

## 📂 Project Structure

```text
├── .gitignore
├── app.py              # Streamlit application UI and prediction pipeline
├── df.pkl              # Cleaned dataset reference with categorical options
├── pipe.pkl            # Trained Scikit-Learn model pipeline
├── requirements.txt    # Project dependencies
├── setup.sh            # Environment setup script (if needed for Linux deployment)
└── Procfile            # Web process file
