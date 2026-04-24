#  House Price Analysis & Outlier Detection (Bangalore Dataset)

##  Project Overview

This project performs **Exploratory Data Analysis (EDA)** and **outlier detection** on a Bangalore house price dataset. The focus is on analyzing **price per square foot** and applying multiple statistical techniques to clean and understand the data.

---

##  Objectives

* Perform basic EDA
* Create `price_per_sqft` feature
* Detect and remove outliers using:

  * Mean & Standard Deviation
  * Percentile Method (5%–95%)
  * IQR (Interquartile Range)
  * Z-score
* Compare methods using boxplots
* Check distribution and apply transformations
* Analyze correlations using heatmap
* Visualize relationships using scatter plots

---

##  Dataset

* Bangalore House Price Dataset
* Features include:

  * `price`
  * `total_sqft`
  * `location`
  * `size`
  * Other housing attributes

---

##  Technologies Used

* Python 
* Pandas
* NumPy
* Matplotlib
* Seaborn
* SciPy

---

##  Workflow

### 1️-Data Cleaning

* Removed missing values
* Converted `total_sqft` into numeric format
* Handled inconsistent values (ranges like "1000-1200")

### 2️- Feature Engineering

* Created:

  ```python
  price_per_sqft = price * 100000 / total_sqft
  ```

### 3️- Outlier Detection Methods

* Mean ± 3 Standard Deviations
* Percentile (5%–95%)
* IQR Method
* Z-score Method

### 4️- Visualization

*  Boxplots (before & after outlier removal)
*  Histograms (distribution check)
*  Heatmap (correlation)
*  Scatter plots (relationship analysis)

---

##  Key Insights

* Dataset contains **significant outliers**
* **IQR method** performed best due to skewed distribution
* Data is **right-skewed**, improved using log transformation
* Strong positive correlation between:

  * `price` and `total_sqft`

---

##  Project Structure

```
house-price-analysis/
│
├── data/
│   └── house_price.csv
│
├── notebooks/
│   └── analysis.ipynb
│
├── outputs/
│   ├── plots/
│   └── cleaned_data.csv
│
├── README.md
└── requirements.txt
```

---

## How to Run

### 1. Clone Repository

```bash
git clone https://github.com/your-username/house-price-analysis.git
cd house-price-analysis
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run Notebook

```bash
jupyter notebook notebooks/analysis.ipynb
```

---

##  Requirements

```
pandas
numpy
matplotlib
seaborn
scipy
```

---

##  Conclusion

* IQR is the most effective method for outlier removal in this dataset
* Log transformation improves normality
* Visualizations help understand relationships between variables

---

##  Author

SHAMSIYA KP

---
