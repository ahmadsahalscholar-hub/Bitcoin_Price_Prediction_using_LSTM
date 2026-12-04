# Bitcoin Price Prediction using LSTM

This project aims to predict the historical price movement of Bitcoin (BTC-USD) using a **Long Short-Term Memory (LSTM)** Deep Learning model.

## 📁 Repository Structure

* `Bitcoin_Price_Prediction_using_LSTM.ipynb` : Jupyter Notebook containing exploratory data analysis, data preprocessing, LSTM model architecture, training, evaluation, and prediction visualization.
* `BTC-USD.csv` : Historical price dataset of Bitcoin against the US Dollar.

## 🛠️ Technologies & Libraries Used

* **Python 3.x**
* **Pandas & NumPy** : Data manipulation and numerical analysis.
* **Matplotlib / Seaborn** : Visualizing price trends and prediction results.
* **Scikit-Learn** : Data normalization (`MinMaxScaler`) and model evaluation metrics (RMSE/MAE).
* **TensorFlow / Keras** : Building and training the LSTM neural network.

## 🚀 How to Run the Project

1. **Clone this repository to your local machine:**
   ```bash
   git clone https://github.com/ahmadsahalscholar-hub/Bitcoin_Price_Prediction_using_LSTM
   cd Bitcoin_Price_Prediction_using_LSTM
   ```

2. **Install the required dependencies:**
   ```bash
   pip install numpy pandas matplotlib scikit-learn tensorflow jupyter
   ```

3. **Launch the Jupyter Notebook:**
   ```bash
   jupyter notebook Bitcoin_Price_Prediction_using_LSTM.ipynb
   ```

## 📊 Model Workflow

1. **Data Loading**: Reading historical market data from `BTC-USD.csv`.
2. **Data Preprocessing**: Cleaning missing values, selecting target features (e.g., *Close* price), scaling values between 0 and 1, and creating time-step sequences (windowing).
3. **LSTM Modeling**: Constructing a `Sequential` LSTM network with `Dropout` layers to prevent overfitting.
4. **Evaluation & Visualization**: Comparing actual market prices against the model's predicted prices.

---
*Disclaimer: This project is developed for educational and data science research purposes only, and should not be taken as financial or investment advice.*
