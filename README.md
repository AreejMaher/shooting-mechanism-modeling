# Robotic Shooting Mechanism Targeting & Analysis

This project analyzes and models the targeting problem for a robotic shooting mechanism. It uses three distinct approaches to calculate the required launch velocity (v) and angle (theta) to hit a specific target coordinate (x, y). The goal is to compare the accuracy of an ideal physics model, a more complex model including drag, and a data-driven machine learning model.

## ✨ Models Developed

This repository contains the implementation of three different targeting models:

### 1. Ideal Inverse Projectile Model
A baseline model that uses inverse projectile motion equations to calculate the required launch parameters for a given target. This model assumes no air resistance.

### 2. Physics-Based Inverse Model with Drag
A more realistic model that incorporates **drag force**. This model iteratively solves for the launch parameters needed to hit the target while accounting for air resistance, which significantly affects the required launch velocity and angle.

### 3. Machine Learning Model (Random Forest)
A data-driven approach using a **Random Forest Regressor** from the Scikit-learn library. This model is trained on a dataset where the inputs are the target coordinates (x, y) and the outputs are the required launch parameters (v, theta), allowing it to learn the complex physics of the system implicitly.

## 🛠️ Tech Stack

* **Language:** Python
* **Libraries:**
    * Scikit-learn (for Random Forest)
    * Matplotlib (for plotting results)
    * NumPy (for numerical calculations)

**Prerequisites:**
    * Python 3 installed.
    * Required libraries installed: `pip install scikit-learn matplotlib numpy`


