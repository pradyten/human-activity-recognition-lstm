# Human Activity Recognition using LSTM Networks

Classifying human activities from smartphone accelerometer and gyroscope sensor data using LSTM deep learning

## 📋 Table of Contents
- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Dataset](#dataset)
- [Methodology](#methodology)
- [Results](#results)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Technologies Used](#technologies-used)
- [Author](#author)

## 🎯 Overview

Classifying human activities from smartphone accelerometer and gyroscope sensor data using LSTM deep learning.

This project demonstrates:
- End-to-end machine learning pipeline
- Data preprocessing and feature engineering
- Model training and evaluation
- Results visualization and interpretation

## 🔍 Problem Statement

Recognizing human activities (walking, sitting, standing, etc.) from wearable sensor data enables applications in healthcare monitoring, fitness tracking, and smart home automation.

## 📊 Dataset

**Source:** Shoaib et al. Sensors Activity Recognition Dataset - smartphone accelerometer and gyroscope readings from multiple subjects

**Note:** The dataset is not included in this repository due to size constraints. Please download it separately from the source mentioned in the notebook or contact the author for access instructions.

## 🔬 Methodology

This project employs the following techniques and models:

- **LSTM**
- **Deep Neural Networks**
- **Time Series Classification**
- **Sensor Fusion**

The notebook includes:
- Exploratory Data Analysis (EDA)
- Data preprocessing and cleaning
- Feature engineering and selection
- Model training and hyperparameter tuning
- Performance evaluation and visualization
- Results interpretation

## 📈 Results

Achieves high classification accuracy on multi-class activity recognition task

Detailed results, metrics, and visualizations are available in the Jupyter notebook.

## 🚀 Installation

### Prerequisites
- Python 3.8 or higher
- pip package manager
- Jupyter Notebook or JupyterLab

### Setup

1. Clone the repository:
```bash
git clone https://github.com/pradyten/human-activity-recognition-lstm.git
cd human-activity-recognition-lstm
```

2. Create a virtual environment (recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install required packages:
```bash
pip install -r requirements.txt
```

4. Download necessary data files (see Dataset section)

## 💻 Usage

1. Launch Jupyter Notebook:
```bash
jupyter notebook
```

2. Open `human-activity-recognition.ipynb` in the Jupyter interface

3. Run the cells sequentially from top to bottom

4. Modify parameters and experiment with different approaches as needed

**Note:** Some cells may require significant computational resources and time to execute, especially model training sections.

## 📁 Project Structure

```
human-activity-recognition-lstm/
│
├── human-activity-recognition.ipynb          # Main analysis notebook
├── requirements.txt              # Python dependencies
├── README.md                     # This file
└── .gitignore                    # Git ignore rules
```

## 🛠 Technologies Used

- **Python** - Primary programming language
- **Jupyter Notebook** - Interactive development environment
- **NumPy & Pandas** - Data manipulation and analysis
- **Matplotlib & Seaborn** - Data visualization
- **Scikit-learn** - Machine learning algorithms and utilities
- **TensorFlow/Keras** - Deep learning framework (if applicable)
- Additional libraries as listed in `requirements.txt`

## 👨‍💻 Author

**Pradyumn Tendulkar**

Data Science Graduate Student | ML Engineer

- GitHub: [@pradyten](https://github.com/pradyten)
- LinkedIn: [Pradyumn Tendulkar](https://www.linkedin.com/in/pradyumn-tendulkar)
- Email: pktendulkar@wpi.edu

---

⭐ If you found this project helpful, please consider giving it a star!

📝 **Note:** This project was developed as part of my Data Science portfolio. Feel free to fork, modify, and use for learning purposes. For any questions or collaboration opportunities, please reach out!
