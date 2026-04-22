# Injury Risk Prediction System

## Overview

The Injury Risk Prediction System is a Python-based machine learning project that predicts the risk level of injury based on user health and injury-related inputs. It uses a Logistic Regression model trained on a synthetically generated dataset to classify injury risk into three levels: Low Risk, Moderate Risk, and High Risk.

Along with injury prediction, the project applies concepts from **Fundamentals of Artificial Intelligence and Machine Learning (AI/ML)** such as supervised learning, probability-based decision making, feature engineering, classification, bias and variance awareness, and data representation. These concepts make the project not only a healthcare prediction tool but also an academic implementation of AI/ML fundamentals. 

The system also calculates Body Mass Index (BMI), provides BMI category feedback, and generates health advice depending on symptoms such as pain, swelling, mobility issues, and previous injuries.

---

## Features

* Generates synthetic training data for model development
* Uses supervised machine learning for classification
* Calculates BMI automatically from height and weight
* Predicts injury risk using Logistic Regression
* Classifies risk into Low, Moderate, and High
* Provides BMI category feedback
* Generates injury-related advice
* Suggests activity restrictions based on injury location
* Includes input validation using exception handling
* Demonstrates practical implementation of AI/ML concepts from coursework

---

## Fundamentals of AI/ML Concepts Used

This project incorporates several topics from the Fundamentals of AI and ML syllabus:

### 1. Intelligent Decision Making

The system acts like a simple intelligent agent by taking user input, analyzing conditions, and making a decision regarding injury risk. This reflects the concept of rational agents in AI. 

### 2. Supervised Learning

The model uses labeled training data where each input is associated with a risk category. Logistic Regression learns patterns from this data and predicts the class for new user inputs. 

### 3. Classification

The project solves a classification problem by assigning users to one of three categories:

* Low Risk
* Moderate Risk
* High Risk

### 4. Feature Engineering

Inputs such as:

* Age
* Sleep
* Pain Level
* Previous Injury
* Swelling
* Mobility Issues
* Injury Location
* Cause of Injury
* BMI (derived feature)

are treated as features used for prediction.

### 5. Probability and Statistical Learning

Logistic Regression uses probability-based classification and concepts related to statistical decision theory introduced in AI/ML fundamentals. 

### 6. Bias and Variance Awareness

The project relates to concepts like underfitting, overfitting, estimators, and validation discussed in the course, even though this is a simplified implementation. 

### 7. Real-World AI Application

This project demonstrates how machine learning can be applied to solve practical health and fitness related problems, matching the course outcome of solving real-world problems using AI techniques. 

---

## Technologies Used

### Programming Language

* Python 3

### Libraries

* Pandas
* Random
* Scikit-learn

### Machine Learning Algorithm

* Logistic Regression

---

## How to Run

### Step 1: Install Python

Check if Python is installed:

```bash
python --version
```

### Step 2: Install Required Libraries

```bash
pip install pandas scikit-learn
```

### Step 3: Save the Code

Save the program as:

```bash
injury_prediction.py
```

### Step 4: Run the Program

```bash
python injury_prediction.py
```

---

## Input

The user enters:

* Age
* Height (cm)
* Weight (kg)
* Hours of sleep
* Pain level (0–10)
* Intensity level (1–3)
* Previous injury (0 or 1)
* Swelling (0 or 1)
* Mobility issue (0 or 1)
* Injury location (0–9)
* Cause of injury (0–4)

### Injury Location Codes

* 0 = Head
* 1 = Neck
* 2 = Shoulder
* 3 = Knee
* 4 = Ankle
* 5 = Back
* 6 = Hip
* 7 = Wrist
* 8 = Elbow
* 9 = Chest

### Cause Codes

* 0 = Sports
* 1 = Gym
* 2 = Accident
* 3 = Fall
* 4 = Other

---

## Output

The program displays:

### BMI Result

Example:

```text
Your BMI is: 24.56  
You have a normal weight.
```

### Risk Prediction

```text
You are at moderate risk of injury.
```

### Advice

```text
Consult a doctor or physiotherapist.  
Avoid knee exercises, running, jumping.
```

---

## Future Improvements

* Use real medical or fitness datasets instead of synthetic data
* Improve accuracy with models like Random Forest or Neural Networks
* Add reinforcement learning for adaptive recommendations
* Include NLP-based symptom analysis
* Add GUI using Tkinter or Streamlit
* Build a web version using Flask or Django
* Include more health indicators such as heart rate and blood pressure
* Integrate wearable sensor data
* Improve recommendations using expert medical knowledge
* Add data visualization
* Store user history for progress tracking

---

## Conclusion

This project combines machine learning, BMI analysis, and rule-based advice to create a simple injury risk prediction system. It also serves as a practical implementation of concepts studied in the Fundamentals of AI and ML course, including supervised learning, classification, feature engineering, and intelligent decision making.
