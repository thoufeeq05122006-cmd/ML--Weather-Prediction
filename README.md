# Implementation of Random Forest Algorithm for Weather Prediction
## AIM:
To write a program to predict daily temperature , PM2.5 pollution level and Energy based on environmental sensor data using Random Forest Algorithm.

## Problem Statement and Dataset



## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Jupyter notebook

## Algorithm
1.Algorithm:
2.Import the required libraries such as Pandas and RandomForestClassifier.
3.Create a dataset containing temperature, humidity and weather conditions.
4.Separate the input features and target variable.
5.Train the Random Forest Classifier using the dataset.
6.Predict the weather condition and display the output.


## Program:
```
/*
Program to implement the Random Forest Algorithm to predict daily temperature , PM2.5 pollution level and Energy based on environmental sensor data.
Developed by: THOUFEEQ AHMED B
Register Number: 212225243003

# Step 1: Import libraries
import pandas as pd
from google.colab import files
from sklearn.ensemble import RandomForestClassifier

# Step 2: Upload dataset
uploaded = files.upload()
df = pd.read_csv(next(iter(uploaded)))

# Step 3: Clean column names
df.columns = df.columns.str.strip()
df.columns = df.columns.str.lower()

# Step 4: Display dataset
print("Weather Dataset:")
print(df.head())

print("\nAvailable Columns:")
print(df.columns.tolist())

# Step 5: Select input and output
X = df[['temperature', 'humidity']]
y = df['weather']

# Step 6: Create Random Forest model
model = RandomForestClassifier(
    n_estimators=100,
    random_state=42
)

# Step 7: Train model
model.fit(X, y)

print("\nModel Training Completed Successfully")

# Step 8: Predict weather
new_data = pd.DataFrame({
    'temperature': [29],
    'humidity': [65]
})

prediction = model.predict(new_data)

print("\nTemperature: 29")
print("Humidity: 65")
print("Predicted Weather:", prediction[0])

*/
```

## Output:
<img width="922" height="314" alt="image" src="https://github.com/user-attachments/assets/4a30a994-7ba1-4a2a-b27c-ca18f7f63098" />



## Result:
Thus, the Random Forest Algorithm was successfully implemented using Python to predict weather conditions based on temperature and humidity.
