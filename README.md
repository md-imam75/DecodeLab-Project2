# Iris Flower Classification using KNN 🌸

This project is a machine learning workflow that demonstrates how to classify Iris flowers into their correct species (Setosa, Versicolor, and Virginica) using the **K-Nearest Neighbors (KNN)** algorithm. It is built using Python within a Jupyter Notebook environment.

## ✨ Features

*   **Data Loading & Preprocessing:** Automatically loads the classic Iris dataset from `scikit-learn` and converts it into a structured Pandas DataFrame.
*   **Data Cleaning:** Includes automated steps to check for missing values, generate statistical summaries, and remove duplicate records.
*   **Feature Scaling:** Uses `StandardScaler` to normalize the feature data, ensuring the KNN algorithm calculates distances accurately without being skewed by different measurement scales.
*   **Model Training:** Implements a `KNeighborsClassifier` (with K=5) to learn patterns from the training data.
*   **Visual Evaluation:** Generates a visually appealing Confusion Matrix heatmap using `seaborn` and outputs a detailed Classification Report to assess the model's accuracy, precision, recall, and f1-score.

## 🛠️ Prerequisites

To run this notebook, you will need **Python 3.x** installed along with the following data science libraries:

*   `pandas`
*   `scikit-learn`
*   `matplotlib`
*   `seaborn`

You can install all the required dependencies quickly using pip:
```bash
pip install pandas scikit-learn matplotlib seaborn
```

## 🚀 How to Run

1. Clone this repository or download the Jupyter Notebook file (`.ipynb`).
2. Open your terminal or command prompt.
3. Navigate to the directory where you saved the notebook.
4. Launch Jupyter Notebook or Jupyter Lab:
   ```bash
   jupyter notebook
   ```
5. Open the notebook file in your browser.
6. Run the cells sequentially (or click **Run All**) to execute the data processing, model training, and evaluation visualizations.

## 📊 Model Performance

Based on the evaluation metrics generated in the notebook, this KNN model performs exceptionally well on the test data split (20% of the dataset):

*   **Accuracy:** 100% (1.00)
*   **Precision, Recall, & F1-Score:** 1.00 across all three species classes.
*   **Confusion Matrix:** The plotted heatmap clearly visualizes that there were exactly 0 misclassifications during testing.

## 🧠 How it Works (Under the Hood)

1. **Splitting:** The data is split into 80% training data and 20% testing data using `train_test_split`.
2. **Scaling:** The features (sepal length, sepal width, petal length, petal width) are standardized so they have a mean of 0 and a standard deviation of 1.
3. **KNN Algorithm:** When making a prediction on a new flower, the algorithm looks at the 5 most similar flowers (nearest neighbors) in the training set and assigns the most common species among them to the new flower.

## 📜 License

This project is open-source and free to use. It serves as an excellent foundational template for exploring classification algorithms and data preprocessing in Python!
