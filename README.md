
# 🧹 Data Cleaning Project — messy_customer_sales_data

This project focuses on cleaning and preprocessing a messy customer sales dataset. Using Python, Pandas, and Regex, the dataset is transformed from inconsistent raw data into a clean, structured, analysis-ready dataset.

## 📁 Dataset Overview
The dataset contained:
- Missing values
- Inconsistent categorical labels
- Mixed text–numeric fields
- Irregular date formats
- Duplicate rows
- Noisy text values
- Numeric columns containing strings (e.g., "52.0 years")

## 🛠 Technologies Used
- Python 3.x
- Pandas
- NumPy
- re (Regular Expressions)

## 🔍 Step-by-Step Data Cleaning Workflow

### 1. Initial Data Profiling
```python
df.shape
df.describe()
df.info()
df.isnull().sum()
```

### 2. Cleaning Text / Categorical Columns
```python
df[col] = df[col].str.lower()
```
Example for Gender:
```python
df['Gender'] = df['Gender'].replace({
    'f': 'female',
    'female': 'female',
    'm': 'male',
    'male': 'male'
})
```

### 3. Cleaning Numeric Columns Using re.sub
```python
df['Age'] = (
    df['Age'].astype(str)
             .str.lower()
             .str.replace(r'[^0-9.\-+]', '', regex=True)
             .str.replace(r'\..*$', '', regex=True)
)
df['Age'] = pd.to_numeric(df['Age'], errors='coerce').astype('Int64')
```

### 4. Handling Missing Values
- Categorical → Mode
- Numeric → Median
- Date → Forward fill (ffill)

### 5. Removing Duplicates
```python
df.drop_duplicates(inplace=True)
```

## ✅ Final Clean Dataset
Dataset is fully ready for analysis, modeling, or visualization.

## 📂 Project Structure
```
project/
│── messy_customer_sales_data.csv
│── cleaned_customer_sales_data.csv
│── data_cleaning.ipynb
│── README.md
```

## 🚀 Future Enhancements
- Outlier detection
- Encoding categorical variables
- Feature engineering
- Predictive modeling
