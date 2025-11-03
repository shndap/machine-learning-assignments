# Machine Learning Assignments

A collection of machine learning homework assignments and projects covering various algorithms and techniques.

## Overview

This repository contains machine learning assignments completed as part of coursework, including implementations of various algorithms, data analysis, and model evaluation.

## Assignments Included

### 1. ML-HW1 (HW1_P1_401110618)
- **Topic**: Basic machine learning algorithms
- **Files**: `notebooks/ML_HW1.ipynb`, `data/submission.csv`
- **Description**: Introduction to fundamental ML concepts and algorithms

### 2. KNN and Ensemble Methods (HW2_P1_401110618)
- **Topic**: K-Nearest Neighbors and ensemble learning
- **Files**: `notebooks/KNN-Ensemble.ipynb`, `data/result.csv`
- **Description**: Implementation and comparison of KNN with ensemble methods

### 3. Clustering and PCA (HW2_P2_401110618)
- **Topic**: Unsupervised learning - clustering and dimensionality reduction
- **Files**: `notebooks/Clustering-PCA.ipynb`, `data/pca_output.csv`
- **Description**: K-means clustering and Principal Component Analysis

### 4. Neural Networks Part 1 (HW4_P1_401110618)
- **Topic**: Neural network fundamentals
- **Files**: `notebooks/hw4mlpq1.ipynb`
- **Description**: Basic neural network implementation and training

### 5. Neural Networks Part 2 (HW4_P2_401110618)
- **Topic**: Advanced neural network concepts
- **Files**: `notebooks/P2 - Questions.ipynb`
- **Description**: Deep learning concepts and applications

### 6. Practical ML Assignment (HW5_P2_401110618)
- **Topic**: Practical machine learning implementation
- **Files**: `notebooks/ML-HW5-Practical Assignment-Q2.ipynb`
- **Description**: Real-world ML problem solving

### 7. Knowledge Distillation (HWP_401110618)
- **Topic**: Model compression and knowledge transfer
- **Files**: `notebooks/HWP_401110618.ipynb`
- **Description**: Implementation of knowledge distillation techniques

### 8. Advanced ML Questions (P1 - Questions)
- **Topic**: Theoretical and practical ML questions
- **Files**: `notebooks/P1 - Questions.ipynb`, `data/training_result.npy`
- **Description**: Comprehensive ML theory and implementation

## Project Structure

```
machine-learning-assignments/
├── notebooks/              # Jupyter notebooks for each assignment
│   ├── ML_HW1.ipynb
│   ├── KNN-Ensemble.ipynb
│   ├── Clustering-PCA.ipynb
│   ├── hw4mlpq1.ipynb
│   ├── P2 - Questions.ipynb
│   ├── ML-HW5-Practical Assignment-Q2.ipynb
│   ├── HWP_401110618.ipynb
│   └── P1 - Questions.ipynb
├── data/                   # Input data and results
│   ├── submission.csv
│   ├── result.csv
│   ├── pca_output.csv
│   └── training_result.npy
├── results/                # Additional output files
├── README.md              # This file
└── push_to_github.sh      # GitHub deployment script
```

## Technologies Used

- **Python**: Primary programming language
- **Jupyter Notebook**: Interactive development environment
- **NumPy**: Numerical computing
- **Pandas**: Data manipulation and analysis
- **Scikit-learn**: Machine learning algorithms
- **TensorFlow/PyTorch**: Deep learning frameworks (where applicable)
- **Matplotlib/Seaborn**: Data visualization

## Key Topics Covered

### Supervised Learning
- Classification algorithms (KNN, Decision Trees, Neural Networks)
- Regression techniques
- Ensemble methods (Random Forest, Gradient Boosting)
- Model evaluation and validation

### Unsupervised Learning
- Clustering algorithms (K-Means, Hierarchical)
- Dimensionality reduction (PCA)
- Feature extraction and selection

### Deep Learning
- Neural network architecture
- Training and optimization
- Knowledge distillation
- Model compression techniques

### Practical Applications
- Real dataset analysis
- Model performance comparison
- Hyperparameter tuning
- Cross-validation techniques

## Setup and Installation

### Prerequisites
- Python 3.7+
- Jupyter Notebook
- Required Python packages (see requirements.txt if available)

### Installation
```bash
# Clone the repository
git clone https://github.com/yourusername/machine-learning-assignments.git
cd machine-learning-assignments

# Install dependencies (if requirements.txt exists)
pip install -r requirements.txt

# Or install common ML packages
pip install numpy pandas scikit-learn matplotlib seaborn jupyter
```

### Running Notebooks
```bash
# Start Jupyter notebook server
jupyter notebook

# Open any notebook from the notebooks/ directory
```

## Usage Examples

### Running a Specific Assignment
```python
# Example: Loading and preprocessing data
import pandas as pd
import numpy as np

# Load dataset
data = pd.read_csv('data/submission.csv')
print(data.head())

# Basic preprocessing
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()
scaled_data = scaler.fit_transform(data)
```

### Model Training Example
```python
# Example: KNN classification
from sklearn.neighbors import KNeighborsClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score

# Split data
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)

# Train model
knn = KNeighborsClassifier(n_neighbors=5)
knn.fit(X_train, y_train)

# Evaluate
predictions = knn.predict(X_test)
accuracy = accuracy_score(y_test, predictions)
print(f"Accuracy: {accuracy:.2f}")
```

## Results Summary

Each assignment includes:
- **Implementation**: Algorithm implementation from scratch or using libraries
- **Analysis**: Performance evaluation and comparison
- **Visualization**: Plots and charts showing results
- **Discussion**: Interpretation of results and insights

## Academic Context

These assignments were completed as part of a Machine Learning course curriculum, demonstrating progressive learning from basic concepts to advanced techniques.

## Contributing

This is an educational repository. For questions or discussions about the implementations, feel free to open an issue.

## License

Educational materials - contact for usage permissions.

## Contact

For academic discussions or collaboration opportunities.
