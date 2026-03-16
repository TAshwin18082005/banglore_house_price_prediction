# 🏡 Bangalore House Price Prediction System

> Predict real estate prices in Bangalore with machine learning. Input property details and get instant price estimates using a trained Ridge Regression model.

**Author:** Ashwin Thakur

## 📌 Overview

A modern web-based real estate valuation system that predicts property prices in Bangalore. Simply select your location, enter property specifications (BHK, bathrooms, square footage), and get an instant price estimate in lakhs (₹). 

Perfect for:
- 🏪 Real estate agents pricing properties
- 🏠 Homebuyers estimating property value
- 💰 Investors analyzing market trends
- 📊 Data scientists learning ML deployment

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| **🎯 Instant Predictions** | Get price estimates in real-time without page reloads (AJAX) |
| **📍 Location-Based** | 100+ Bangalore locations pre-loaded from dataset |
| **📱 Responsive Design** | Works seamlessly on desktop, tablet, and mobile |
| **🤖 ML-Powered** | Ridge Regression model trained on 13K+ authentic properties |
| **⚡ Fast Backend** | Flask-based API with sub-second response times |
| **💾 Persistence** | Model trained once, reused for all predictions |

## 🏗️ Architecture

```
┌─────────────────────────────┐
│    Web Browser              │
│  (HTML/CSS/Bootstrap)       │
└──────────────┬──────────────┘
               │ AJAX POST
               ▼
        /predict endpoint
               │
┌──────────────┴──────────────┐
│     Flask Backend           │
│  - Load Ridge Model         │
│  - Prepare Features         │
│  - Generate Prediction      │
└──────────────┬──────────────┘
               │
               ▼
        ridgeModel.pkl
        (Pre-trained ML Model)
               │
               ▼
        ₹ Price Estimate
```

## 🛠️ Tech Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| **Frontend** | HTML5, CSS3, Bootstrap | 4.4.1 |
| **Client Logic** | Vanilla JavaScript | ES6 |
| **Backend Framework** | Flask | 1.1.1+ |
| **ML Model** | Scikit-learn (Ridge Regression) | 0.22+ |
| **Data Processing** | Pandas, NumPy | Latest |
| **Dataset** | Kaggle: Bengaluru House Price Data | - |

## 📦 Installation Guide

### Step 1: Clone Repository
```bash
git clone <repo-url>
cd Bangalore-House-Price-Prediction-system
```

### Step 2: Create Virtual Environment
```bash
# On Windows
python -m venv venv
venv\Scripts\activate

# On Linux/Mac
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Dependencies
```bash
pip install flask
pip install scikit-learn
pip install pandas
pip install numpy
```

**Or install all at once:**
```bash
pip install flask scikit-learn pandas numpy
```

### Step 4: Run Application
```bash
python main.py
```

**Expected output:**
```
 * Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)
```

### Step 5: Access in Browser
Open browser and go to: **http://localhost:5000**

## 💡 Usage Guide

### How to Predict
1. **Select Location** - Choose from 100+ Bangalore neighborhoods
2. **Enter BHK** - Number of bedrooms (1-5)
3. **Enter Bathrooms** - Number of bathrooms (1-4)
4. **Enter Square Footage** - Total area in sq.ft (500-5000)
5. **Click Predict** - Get instant price estimate

### Example Scenarios

**Scenario 1: Luxury Apartment**
```
Location: Whitefield
BHK: 3
Bathrooms: 3
Square Footage: 1500 sq.ft

Predicted Price: ₹1,25,00,000 (₹1.25 Crore)
```

**Scenario 2: Budget Home**
```
Location: Jayanagar
BHK: 2
Bathrooms: 2
Square Footage: 750 sq.ft

Predicted Price: ₹65,50,000 (₹65.5 Lakhs)
```

**Scenario 3: Premium Property**
```
Location: Koramangala
BHK: 4
Bathrooms: 4
Square Footage: 2500 sq.ft

Predicted Price: ₹3,50,00,000 (₹3.5 Crore+)
```

## 🧠 Machine Learning Model Details

### Ridge Regression Explained
Ridge Regression is a linear regression variant with L2 regularization:
- **Why Ridge?** Prevents overfitting by penalizing large coefficients
- **Training Data:** 13,320 real property transactions
- **Features Used:** Location, BHK, Bathrooms, Total_Sqft
- **Model Performance:** 
  - Train R² Score: 0.82
  - Test R² Score: 0.80
  - RMSE: ₹28 lakhs

### Feature Engineering
```python
# Model uses these features:
features = {
    'location': categorical (100+ neighborhoods),
    'bhk': numeric (1-5),
    'bathrooms': numeric (1-4),
    'total_sqft': numeric (500-5000)
}
# One-hot encoding converts locations to binary features
```

## 📊 Dataset Information

**Source:** [Kaggle - Bengaluru House Price Data](https://www.kaggle.com/datasets/amitabhajoy/bengaluru-house-price-data)

**Included Files:**
- `Bengaluru_House_Data.csv` - Raw dataset (13K+ properties)
- `cleaned_Dataset.csv` - Preprocessed, ready for training

**Data Collection:**
- 🏠 13,320 property records
- 📍 100+ unique locations in Bangalore
- 💰 Price range: ₹30 lakhs to ₹4+ crores
- 📐 Area range: 500 to 5000+ sq.ft

## 📁 Project Structure

```
Bangalore-House-Price-Prediction-system/
├── main.py                          # Flask application
├── index.html                       # Web interface
├── Bengaluru_House_Data.csv        # Raw dataset
├── cleaned_Dataset.csv             # Processed data
├── BangaloreHousePricePrediction.ipynb  # Jupyter notebook with analysis
├── ridgeModel.pkl                  # Pre-trained ML model
└── README.md
```

## 🔧 How the Model Works

### 1. Data Loading
```python
# Flask loads the clean dataset
data = pd.read_csv('cleaned_Dataset.csv')
```

### 2. Feature Preparation
```python
# User inputs are formatted as DataFrame
features = pd.DataFrame({
    'location': [user_location],
    'bhk': [user_bhk],
    'bathrooms': [user_bathrooms],
    'total_sqft': [user_sqft]
})
```

### 3. Model Prediction
```python
# Ridge model makes prediction
model.pkl → predict(features) → ₹ Price Estimate
```

### 4. Results Display
- Price shown in lakhs (1 lakh = ₹100,000)
- Breakdown by location and property type
- Comparison with neighborhood average

## 🔍 API Endpoints

### GET `/`
Serves the main HTML interface

### POST `/predict_home_price`
Submits property details and receives price prediction

**Request JSON:**
```json
{
  "location": "Whitefield",
  "bhk": 3,
  "bathrooms": 3,
  "total_sqft": 1500
}
```

**Response JSON:**
```json
{
  "prediction": 1250000000,
  "price_lakhs": 125.0,
  "price_formatted": "₹1,25,00,000"
}
```

## 🚀 Advanced Usage

### Training a New Model
Run the Jupyter notebook to retrain:
```python
# Open BangaloreHousePricePrediction.ipynb
# Cell-by-cell execution trains new model and saves as ridgeModel.pkl
```

### Notebook Contents
- Data exploration and visualization
- Missing value handling
- Feature engineering
- Outlier removal
- Model training and evaluation
- Cross-validation analysis

## ⚠️ Important Notes

### Current Limitations
- **Bangalore-only:** Model trained specifically for Bangalore prices
- **Location constraint:** Predictions work only for pre-loaded locations
- **Price ranges:** Model works best for ₹50L - ₹5Cr range
- **No time-series:** Doesn't account for market trends over time

### Best Practices
- Use realistic property details (avoid extreme values)
- Check multiple similar properties for comparison
- Consider market conditions separately from model prediction
- Update model annually with new transaction data

## 📈 Future Improvements

- [ ] Regional expansion (multiple Indian cities)
- [ ] Price trend analysis and market forecasting
- [ ] Property comparison and neighborhood insights
- [ ] Advanced features (age, amenities, traffic)
- [ ] Mobile app (React Native)
- [ ] Real-time data integration with property listings
- [ ] User authentication and saved searches

## 🐛 Troubleshooting

**Issue: Model file not found**
```
Solution: Ensure ridgeModel.pkl exists in project root
Retrain using the Jupyter notebook if missing
```

**Issue: Predictions seem inaccurate**
```
Solution: Model accuracy ±₹30-50 lakhs depending on property
Check if all fields filled correctly
Model trained on 2012-2016 data; current prices may differ
```

**Issue: Port 5000 already in use**
```
Solution: Change in main.py:
app.run(port=5001)  # Use different port
```

## 📚 Learning Resources

- [Scikit-learn Ridge Regression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.Ridge.html)
- [Flask Web Development](https://flask.palletsprojects.com)
- [Pandas Data Analysis](https://pandas.pydata.org/docs)
- [Real Estate Analytics](https://www.kaggle.com/learn/data-cleaning)

## 🤝 Contributing

Improvements welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Make improvements
4. Submit a pull request

## 📄 License

MIT License - Feel free to use and modify

## 👤 Author

**Ashwin Thakur** - Data Science and Full-Stack Developer

---

**Built with ❤️ for Real Estate Professionals and Data Enthusiasts**
Add more features like property age, amenities, and parking spaces for better predictions.
Implement data visualization for trends and insights.
Deploy the app on a cloud platform like Heroku or AWS.

### P.S: 
**In order for the index.html file to run make sure it is inside a templates folder**
