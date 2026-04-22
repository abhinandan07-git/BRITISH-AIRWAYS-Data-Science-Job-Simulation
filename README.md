# ✈️ British Airways Job Simulation

## 📌 Overview

This project is based on a real-world airline business scenario, focusing on flight operations analysis and customer booking prediction.

The project combines:

* Flight schedule analysis for lounge demand estimation
* Customer booking behavior modeling using machine learning

The goal is to demonstrate how data science can support strategic decision-making in the airline industry..

 ## 📂 Project Structure

```
├── British_Airways_Virtual_Internship_Task_1_.ipynb   # Lounge Demand Analysis
├── British_Airways_Task_2_.ipynb                      # Booking Prediction Model
├── British Airways Summer Schedule Dataset.xlsx       # Flight dataset
├── customer_booking.csv                               # Booking dataset
└── README.md                                          # Documentation
```
**📁 1. Flight Schedule Dataset**

File: British Airways Summer Schedule Dataset - Forage Data Science Task 1.xlsx

Contains detailed flight and passenger data used for lounge demand modeling.

**Key Features**:

* Flight details: Date, Time, Route, Region, Haul
* Aircraft & capacity: Seat distribution across classes
* Passenger tiers: Tier1, Tier2, Tier3 eligibility

⸻

**📁 2. Customer Booking Dataset**

File: customer_booking.csv

Contains customer booking behavior and preferences.

**Key Features:**

* Booking details: passengers, route, booking origin
* Behavioral features: purchase lead, stay duration
* Preferences: baggage, meals, seat selection
* Target Variable: booking_complete

## 🚀 Installation

### 1️⃣ Clone the repository:

```bash
https://github.com/abhinandan07-git/BRITISH-AIRWAYS-Data-Science-Job-Simulation.git
```

### 2️⃣ Install dependencies:

Ensure you have the following Python packages installed:

- `sicklit-learn`

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`



Install them with:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## 🔍 Methodology

**✈️ Task 1: Lounge Eligibility Modeling**

**Step 1: Data Exploration**

* Understand flight schedule dataset
* Analyze routes, regions, and passenger tiers

**Step 2: Flight Grouping**

Flights are grouped based on:

* Time of day
* Haul type (Short / Long)
* Destination region

**Step 3: Eligibility Estimation**

* Assign estimated percentages for:
    * Tier 1 passengers
    * Tier 2 passengers
    * Tier 3 passengers

**Step 4: Lounge Demand Calculation**

* Estimate number of passengers eligible for lounge access
* Create a Lounge Eligibility Lookup Table

**Step 5: Justification**

* Explain grouping strategy
* Define assumptions
* Ensure scalability of the model

⸻

**🤖 Task 2: Customer Booking Prediction**

**Data Preprocessing**

* Handle missing values
* Encode categorical variables
* Feature scaling

**Feature Engineering**

* Create meaningful variables (e.g., booking patterns)

**Model Training**

* Train a Random Forest model
* Analyze feature importance

**Model Evaluation**

* Cross-validation
* Accuracy, Precision, Recall, F1-score

**Interpretation**

* Identify key drivers influencing booking completion

## 📊 Visualizations

Some visualizations generated during the analysis include:

<img width="589" height="453" alt="image" src="https://github.com/user-attachments/assets/4f77464c-7367-4685-9953-41d6533dcc9e" />
<img width="529" height="433" alt="image" src="https://github.com/user-attachments/assets/c7e03aa9-3db8-40f6-a787-748ec6e33973" />
<img width="981" height="545" alt="image" src="https://github.com/user-attachments/assets/8401d861-7c0e-4f97-adf3-6b3192f37c52" />


*(Presentations contain detailed visuals.)*

## 🛠️ Technologies Used

* **Python**
* **Pandas & NumPy** – Data analysis
* **Matplotlib & Seaborn** – Visualization
* **Scikit-learn** – Machine learning
* **Random Forest** – Predictive modeling

## 📌 Future Improvements

* Use advanced models (XGBoost, LightGBM)
* Improve lounge demand estimation using real data
* Deploy model using Streamlit
* Integrate real-time airline data
* Automate reporting dashboards

## 📌 Conclusion

This project demonstrates how data science can be applied to:

* Estimate airport lounge demand
* Predict customer booking behavior
* Support strategic airline decision-making
