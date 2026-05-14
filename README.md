# Sonar Signal Classification

This project contains a Machine Learning pipeline to classify sonar signals as either bouncing off a **Mine** (`M`) or a **Rock** (`R`). It leverages a Logistic Regression model implemented using `scikit-learn`.

## Dataset
- The project uses a dataset consisting of sonar return readings (`sonar data.csv`).
- There are 208 observations in total.
- Each observation has 60 numerical features representing the energy within a particular frequency band, integrated over a certain period of time.
- The 61st column contains the target labels: 'M' for Mine and 'R' for Rock.

## Requirements
To run the Jupyter Notebook, you need the following libraries installed:
- `numpy`
- `pandas`
- `scikit-learn`
- `jupyter` (to run the `.ipynb` file)

## Implementation Details
1. **Data Loading and Exploration**: The dataset is loaded using Pandas without a header since all columns are numerical features (except the target).
2. **Data Splitting**: The data is split into 90% training and 10% test parts. The split is stratified based on the target labels to ensure a representative ratio of Mines vs Rocks in both sets.
3. **Model Selection**: A **Logistic Regression** classifier is trained on the training data.
4. **Evaluation**:
   - Training Accuracy: ~83.4%
   - Testing Accuracy: ~76.2%
5. **Prediction System**: A predictive system is included at the end of the notebook that can take a new 60-feature tuple of values, reshape it, and predict whether the hidden object is a Rock or a Mine.

## Usage
1. Clone or download the repository.
2. Ensure `sonar data.csv` is located in the same directory as the `sonar_signal_classification.ipynb` notebook.
3. Start the Jupyter Notebook server:
   ```bash
   jupyter notebook
   ```
4. Open `sonar_signal_classification.ipynb` and run all cells to see the results and predictive process.
