# Principal Component Analysis (PCA) - Formative Assignment
## Advanced Linear Algebra Course

### 📋 Project Description
Implementation of Principal Component Analysis (PCA) from scratch using NumPy. This project analyzes ride-sharing data from Kenya, applying dimensionality reduction techniques while preserving maximum variance.

### 📊 Dataset
**File:** `Train.csv`  
**Source:** [Sendy Logistics Challenge - Zindi](https://zindi.africa/competitions/sendy-logistics-challenge/data)  
**Size:** 21,202 rows × 29 columns  

**Features:** 
- Temporal data (placement, pickup, arrival times)
- Geospatial data (latitude, longitude coordinates)
- Operational data (distance, temperature, precipitation)
- Categorical data (vehicle type, platform, business type)

**Data Characteristics:**
- ✅ Contains missing values (Temperature, Precipitation columns)
- ✅ Contains non-numeric columns (Order No, User Id, Vehicle Type, etc.)
- ✅ African-sourced data (Kenya-based ride-sharing service)

### 🚀 Installation & Setup

#### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)
- Virtual environment support

#### Step 1: Clone Repository
```bash
git clone <your-repo-url>
cd PCA
```

#### Step 2: Create Virtual Environment
```bash
python -m venv venv
```

#### Step 3: Activate Virtual Environment

**Linux/Mac:**
```bash
source venv/bin/activate
```

**Windows:**
```bash
venv\Scripts\activate
```

#### Step 4: Install Dependencies
```bash
pip install -r requirements.txt
```

### 📦 Dependencies
- `numpy >= 1.21.0` - Numerical computing
- `pandas >= 1.3.0` - Data manipulation
- `matplotlib >= 3.4.0` - Visualization
- `jupyter >= 1.0.0` - Notebook interface

### 🎯 Usage

#### Launch Jupyter Notebook
```bash
jupyter notebook PCA_Formative_1.ipynb
```

#### Run the Analysis
1. Open `PCA_Formative_1.ipynb` in Jupyter
2. Click **"Kernel"** → **"Restart & Run All"**
3. Wait for all cells to execute
4. Review outputs and visualizations

### 📈 Expected Results

**Dimensionality Reduction:**
- Original dimensions: ~20+ features
- Reduced dimensions: 5-10 principal components (based on 90% variance threshold)
- Variance retained: 85-95%

**Key Outputs:**
1. ✅ Standardized dataset (mean=0, std=1)
2. ✅ Covariance matrix (n_features × n_features)
3. ✅ Eigenvalues and eigenvectors (sorted descending)
4. ✅ Explained variance ratios per component
5. ✅ Projected data in lower-dimensional space
6. ✅ Comprehensive visualizations (before/after PCA)

### 📊 Visualizations Included

1. **Original Feature Space** - Scatter plot of first 2 features
2. **Principal Component Space** - PC1 vs PC2 with variance labels
3. **Scree Plot** - Eigenvalues by component number
4. **Cumulative Variance Plot** - Variance explained progression
5. **Side-by-Side Comparison** - Before and after transformation

### 🔬 Implementation Details

**PCA Algorithm (Implemented from Scratch):**

1. **Data Preprocessing**
   - Handle missing values (mean imputation)
   - Encode non-numeric columns (label encoding)
   - Remove identifier columns

2. **Standardization** (Manual - NO sklearn)
   ```
   Z = (X - μ) / σ
   ```

3. **Covariance Matrix**
   ```
   Cov(X) = X^T · X / (n-1)
   ```

4. **Eigendecomposition**
   ```
   Av = λv
   ```

5. **Component Sorting**
   - Sort eigenvalues in descending order
   - Sort eigenvectors accordingly

6. **Dynamic Component Selection**
   - Based on cumulative explained variance (90% threshold)
   - Kaiser criterion (eigenvalue > 1)

7. **Data Projection**
   ```
   T = X · W
   ```

**Important:** Core PCA implementation uses **only NumPy** (sklearn may be used for validation only)

### 📁 Project Structure
```
PCA/
├── PCA_Formative_1.ipynb      # Main notebook with implementation
├── Train.csv                   # Dataset (ride-sharing data)
├── README.md                   # This file
├── requirements.txt            # Python dependencies 
├── venv/                       # Virtual environment
└── .gitignore                 # Git ignore file
```

### 📚 Mathematical Reference

**Key Formulas:**

1. **Standardization:** Z = (X - μ) / σ
2. **Covariance:** Cov(X) = X^T · X / (n-1)
3. **Eigendecomposition:** Av = λv
4. **Explained Variance:** ratio_i = λ_i / Σλ
5. **Projection:** T = X · W

### 🐛 Troubleshooting

**Issue: Module not found**
```bash
# Ensure venv is activated
source venv/bin/activate  # Linux/Mac
# OR
venv\Scripts\activate  # Windows

# Reinstall dependencies
pip install -r requirements.txt
```

**Issue: Jupyter not found**
```bash
pip install jupyter
```

**Issue: Kernel not available**
```bash
python -m ipykernel install --user --name=venv
```

**Issue: Train.csv not found**
- Ensure `Train.csv` is in the same directory as the notebook
- Check file name matches exactly (case-sensitive)

### 👤 Author
**Hassan**  
Advanced Linear Algebra Course  
Formative Assignment - February 2026

### 📄 License
Educational project for academic purposes only.