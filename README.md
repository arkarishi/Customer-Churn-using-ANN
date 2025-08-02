# Customer Churn Prediction with Artificial Neural Network

## Project Overview
This project implements an Artificial Neural Network (ANN) to predict customer churn for a telecommunications company. The model analyzes various customer features to determine the likelihood of a customer leaving the service.

## Dataset
The dataset contains customer information including:
- **Demographics**: Gender, age, partner status, dependents
- **Account Information**: Tenure, contract type, payment method, paperless billing
- **Services**: Phone service, multiple lines, internet service, online security, online backup, device protection, tech support, streaming TV, streaming movies
- **Charges**: Monthly charges, total charges
- **Target**: Churn (Yes/No)

## Project Structure
```
Customer Churn ANN/
├── main.ipynb              # Main Jupyter notebook with complete analysis
├── customer_churn.csv      # Dataset
├── requirements.txt        # Python dependencies
├── .gitignore             # Git ignore file
└── README.md              # This file
```

## Setup Instructions

### 1. Clone or Download the Repository
```bash
git clone <your-repository-url>
cd "Customer Churn ANN"
```

### 2. Create Virtual Environment
```bash
python -m venv venv
```

### 3. Activate Virtual Environment
```bash
# On macOS/Linux:
source venv/bin/activate

# On Windows:
venv\Scripts\activate
```

### 4. Install Dependencies
```bash
pip install -r requirements.txt
```

### 5. Launch Jupyter Notebook
```bash
jupyter notebook main.ipynb
```

## Data Preprocessing Steps
1. **Data Loading**: Load customer churn dataset
2. **Data Cleaning**: 
   - Remove customer ID (non-predictive)
   - Handle missing values in TotalCharges column
   - Convert TotalCharges to numeric format
3. **Data Visualization**: 
   - Analyze churn distribution by tenure
   - Analyze churn distribution by monthly charges
4. **Feature Engineering**:
   - Standardize categorical values ("No phone service" → "No", "No internet service" → "No")
   - Binary encoding for Yes/No columns
   - One-hot encoding for categorical variables (InternetService, PaymentMethod, Contract)
   - Feature scaling using MinMaxScaler for numerical columns

## Model Architecture
- **Input Layer**: 26 features (after preprocessing)
- **Hidden Layer**: 20 neurons with ReLU activation
- **Output Layer**: 1 neuron with Sigmoid activation (binary classification)
- **Optimizer**: Adam
- **Loss Function**: Binary Crossentropy
- **Training**: 100 epochs

## Model Performance

### Confusion Matrix Results
```
Predicted:    No    Yes
Actual: No   889   110
        Yes  191   217
```

### Performance Metrics
| Metric | Value |
|--------|-------|
| **Accuracy** | 79% |
| **Precision (No Churn)** | 82% |
| **Precision (Yes Churn)** | 66% |
| **Recall (No Churn)** | 89% |
| **Recall (Yes Churn)** | 53% |

### Model Interpretation
- The model performs better at identifying customers who **won't churn** (89% recall)
- **53% recall** for churn detection means the model identifies about half of the customers who will actually churn
- This is typical in churn prediction due to class imbalance (more customers stay than leave)

## Key Insights
1. **Tenure**: Customers with shorter tenure are more likely to churn
2. **Monthly Charges**: Higher monthly charges correlate with increased churn probability
3. **Contract Type**: Month-to-month contracts show higher churn rates
4. **Internet Service**: Fiber optic customers tend to churn more than DSL customers

## Technologies Used
- **Python 3.10**
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computing
- **Matplotlib**: Data visualization
- **Seaborn**: Statistical data visualization
- **Scikit-learn**: Data preprocessing and metrics
- **TensorFlow/Keras**: Neural network implementation

## Future Improvements
1. **Handle Class Imbalance**: Use SMOTE or class weights
2. **Feature Engineering**: Create new features from existing ones
3. **Hyperparameter Tuning**: Optimize network architecture and training parameters
4. **Cross-Validation**: Implement k-fold cross-validation for better performance estimation
5. **Ensemble Methods**: Combine multiple models for better predictions

## Usage
After setting up the environment and running the notebook:
1. The model will be trained automatically
2. Performance metrics will be displayed
3. Confusion matrix visualization will be generated
4. You can modify hyperparameters and retrain the model

## Contributing
Feel free to fork this project and submit pull requests for improvements.

## License
This project is for educational purposes.

---
**Author**: Arkaprovo Sarkar
