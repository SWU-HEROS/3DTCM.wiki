# 1. Project Overview

## 1.1 Introduction

**PrivCrowd Twin** is a crowd management and congestion forecasting system based on a 3D digital twin.
It is an integrated analytics platform that learns from real-world subway passenger data to forecast future congestion, visualizes the results in a Unity-based 3D environment, and simultaneously performs personal data de-identification.

This project aims to implement a **crowd management system capable of real-time policy simulation** by integrating an AI forecasting model, a FastAPI backend, a MongoDB database, and the Unity simulation engine.

### Objectives

* Forecast future crowd levels based on real-world data
* Visualize congestion in a 3D digital twin environment
* Process data securely with privacy protection considerations
* Simulate risk-response policies, such as station-skipping operations

### Development Environment

* **Unity 2022.3.28f1 LTS**
* **Python 3.10.7**
* FastAPI
* MongoDB
* Prophet (time-series forecasting model)

---

## 1.2 Key Features

### 1) Prophet-Based Time-Series Forecasting Model

* Trains on subway boarding and alighting data from 2022 to 2024
* Incorporates the day of the week, month, time, and event status (e.g., Halloween)
* Evaluates model performance through cross-validation
* Stores forecasting results in the database and applies them in Unity

---

### 2) Real-Time API and Database Integration

* Processes forecasting requests through the FastAPI server
* Stores the predicted number of passengers in MongoDB
* Creates crowd objects in Unity after retrieving data from the database

---

### 3) Three-Level Personal Data De-Identification Model

```
Level 1 (Identifiable Personal Information Level)
: Includes all information, such as phone numbers and IMSI values.

Level 2 (Partially Masked Personal Information Level)
: Partially masks phone numbers (e.g., 010-****-5432), removes IMSI values, and groups ages into categories.

Level 3 (Fully Masked Personal Information Level)
: Completely removes phone numbers and IMSI values and broadly generalizes age groups (e.g., Youth and Senior).
```

---

# 2. Installation & Usage

## 2.1 Installation

### 1) Clone the Repository

```bash
git clone https://github.com/SWU-HEROS/SWU_HEROS.git
cd SWU_HEROS
```

---

### 2) Development Environment Requirements

#### Unity

* Unity 2022.3.28f1 LTS is required.
  Install this version through Unity Hub, and then open the project.

#### Python

* Python 3.9–3.11 is recommended.
* Check the Python version:

```bash
python --version
```

---

### 3) Install Python Dependencies (Backend Dependencies)

Install the required packages using `requirements.txt` in each backend module directory.

#### Install dataGenerator Dependencies

```bash
cd dataGenerator
pip install -r requirements.txt
cd ..
```

#### Install predictAPI Dependencies

```bash
cd predictAPI
pip install -r requirements.txt
cd ..
```

The use of a virtual environment is recommended.

Create a virtual environment:

```bash
python -m venv venv
```

Windows:

```bash
venv\Scripts\activate
```

macOS / Linux:

```bash
source venv/bin/activate
```

Then run `pip install -r requirements.txt` in each directory.

---

## 2.2 Usage

### 1) Configure the Database

* Start the MongoDB server
* Import the collected subway boarding and alighting data into MongoDB
* Check the configuration files of each backend module for database connection information

---

### 2) Run the Backend Server

Run the FastAPI server from the `predictAPI` directory:

```bash
cd predictAPI
uvicorn main:app --reload
```

After the server starts, the forecasting and de-identification APIs are enabled.

Default access address:

```
http://127.0.0.1:8000
```

API documentation:

```
http://127.0.0.1:8000/docs
```

---

### 3) Run the Unity Simulation

1. Open the project in Unity Hub
2. Select 'Partial Masking' or 'Full Masking'
3. Click the Simulation button
4. Select the station-skipping option and review the simulation results

Unity retrieves the predicted passenger-count data stored in MongoDB and creates crowd objects accordingly.

---

### 4) Review the Results

* Observe color changes for each 1 m² cell in the digital twin view
* Visualize congestion according to the number of people within each cell
* Trigger the policy logic for station-skipping operations when the risk threshold is exceeded
* Review the following information after the simulation ends:

  * Total elapsed time
  * Number of station-skipping operations
  * Risk occurrence statistics

---

# 3.3 Data Flow Architecture

1. Collect subway data
2. Train the Prophet model
3. Store the predicted passenger count in the database
4. Retrieve the passenger count in Unity
5. Generate and move avatars
6. Calculate cell density and visualize risk levels
7. Apply the policy for station-skipping operations and generate a report

---

# 4. Contributing

## 4.1 Reporting Bugs and Suggesting Features

Please use the **Issues tab** in the GitHub repository.

---

## 4.2 Contributing Code

1. Fork the repository
2. Create a new branch

```
feature/new-feature
bugfix/issue-id
```

3. Commit and push the changes
4. Create a Pull Request

---

# 5. Appendix and License

## 5.1 Contact

Repository: SWU-HEROS/SWU_HEROS

Maintainer: HEROS Team

---

## 5.2 Project Status

* Current version: v1.0.0
* Last updated: 2025.09

---

## 5.3 License

This project is distributed under the **MIT License**.
For more information, refer to the LICENSE file in the root directory.

---
