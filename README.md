# Heart Failure Prediction Project

## 👥 Team & Acknowledgments
I am incredibly proud of the hard work and dedication I contributed to this project, which was successfully developed in close collaboration with my outstanding team members: **Elba Barrueta Arteach, Unai Olaizola Osa, Naia Lorente Martínez, and Alba Delgado Ortega**. Every member, myself included, played a crucial role in bringing this complex analysis to life. 

* **Group Number:** 13
* **Date:** 23/12/2024
* **Time Spent on Project:** 184 Hours

---

## 📊 Project Overview
This project is centered around predicting Cardiovascular Diseases (CVDs), which represent the leading global cause of death. We utilized a dataset containing the medical records of 299 patients. The data consists of 13 key features that closely track patient health metrics and medical outcomes.

* **Dataset Name:** Heart Failure Prediction
* **Data Source:** [Kaggle - Heart Failure Clinical Data](https://www.kaggle.com/datasets/andrewmvd/heart-failure-clinical-data)

---

## 🩺 Dataset Features
The dataset contains the following 13 variables used for our analysis:

* **Age:** The patient's age, ranging from 40 to 95 years.
* **Medical Conditions (Boolean):** Anaemia, Diabetes, High_blood_pressure, and Smoking are boolean variables indicating whether the patient has these specific conditions.
* **Creatinine_phosphokinase:** A measurement of the CPK enzyme levels in the blood.
* **Ejection_fraction:** A metric indicating the percentage of blood leaving the heart during each contraction.
* **Platelets:** Captures the platelet count in the patient's blood.
* **Serum Levels:** Serum_creatinine and Serum_sodium variables measure their respective serum levels in the blood.
* **Sex:** A binary variable denoting the patient's gender.
* **Time:** The total duration of the follow-up period, measured in days.
* **Death_event (Target Variable):** Indicates whether the patient died during the follow-up period.

---

## ⚠️ Main Difficulties Encountered
Throughout the 184 hours of development, our team tackled several significant technical hurdles:

* **Class Imbalance:** Our primary difficulty was managing the class imbalance present in our main target variable, `DEATH_EVENT`.
* **Outlier Management:** We encountered various outliers in the data that complicated the cleaning and development process.
* **Hyperparameter Tuning:** It was challenging to find the best hyperparameter configurations to maximize our evaluation metrics. This required us to implement different approaches depending on the model.
* **Regression Issues:** Working with regression was particularly difficult, as the majority of the models failed to provide strong results.