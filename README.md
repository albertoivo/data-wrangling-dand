# Brazilian E-commerce Data Wrangling Project

## Motivation

This project analyzes Brazilian e-commerce data to answer key business questions about product categories and sales patterns. The goal is to demonstrate a complete data wrangling workflow: gathering, assessing, cleaning, storing, and analyzing real-world data.

**Key Questions:**
- What are the best-selling product categories in Brazil?
- How do sales patterns vary over time?

## Dataset

The project uses Olist Brazilian e-commerce datasets containing:
- Customer information
- Orders and order items
- Product details
- Sales data from 2016-2018

## Project Structure

```
├── data_raw/              # Original datasets
├── data_clean/            # Cleaned datasets  
├── data_wrangling_project.ipynb  # Main analysis notebook
└── README.md
```

## How to Run

### Prerequisites
- Python 3.8+
- Jupyter Notebook

### Setup with Virtual Environment

1. **Clone/Download the project**
   ```bash
   cd data-wrangling-dand
   ```

2. **Create virtual environment**
   ```bash
   python -m venv venv
   ```

3. **Activate virtual environment**
   
   **On Windows:**
   ```bash
   venv\Scripts\activate
   ```
   
   **On macOS/Linux:**
   ```bash
   source venv/bin/activate
   ```

4. **Install required packages**
   ```bash
   pip install -r requirements.txt
   ```

5. **Start Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

6. **Open the project**
   - Navigate to `data_wrangling_project.ipynb`
   - Run all cells to see the complete analysis

### Deactivate Environment
```bash
deactivate
```

## Results

The analysis reveals:
- **Bed/table/bath products** are the top-selling category
- **August** shows peak sales activity
- Clear seasonal patterns in Brazilian e-commerce

## Data Quality

The project addresses:
- Missing values in product dimensions
- Incorrect data types
- Inconsistent naming conventions
- Multiple variables for same concepts

## Technologies Used

- **Python**: Data processing and analysis
- **Pandas**: Data manipulation
- **Matplotlib**: Data visualization
- **Jupyter**: Interactive analysis environment
