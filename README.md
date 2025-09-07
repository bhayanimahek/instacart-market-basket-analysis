# Instacart Market Basket Analysis

A comprehensive data analysis project using the **Instacart Market Basket dataset**. This project demonstrates the full data science workflow, including **data ingestion, cleaning, exploratory data analysis (EDA), data fusion, feature engineering, visualization, and report generation**.

---

## 📂 Dataset

The project uses the following CSV files from the Instacart dataset:

- `orders.csv` - Information about orders placed by users.
- `order_products__prior.csv` - Products included in prior orders.
- `products.csv` - Product names with aisle and department info.
- `aisles.csv` - Names of aisles.
- `departments.csv` - Names of departments.

> **Note:** Due to the large size of the dataset (~200MB), it is not included in this repository. Please download it from Kaggle:

[Download Instacart Market Basket Dataset](https://www.kaggle.com/datasets/psparks/instacart-market-basket-analysis)

---

## 🛠 Features & Methodology

1. **Data Loading & Preprocessing**  
   - Loaded all CSVs into pandas DataFrames  
   - Checked for missing values and duplicates  
   - Handled outliers using the IQR method  

2. **Exploratory Data Analysis (EDA)**  
   - Statistical summary of datasets  
   - Visualizations: distributions, top products, top users, and order patterns  

3. **Data Fusion & Feature Engineering**  
   - Merged datasets into a single master dataset  
   - Created features at three levels:
     - **User-Level**: total orders, avg days between orders, reorder ratio  
     - **Product-Level**: total orders per product, reorder frequency, unique users  
     - **Order-Level**: total products per order, average add_to_cart_order  

4. **Data Validation**  
   - Row count checks  
   - Missing values handled  
   - Duplicate and aggregation checks  

5. **Visualization & Reporting**  
   - Top users and products  
   - Average products per order by day of week  
   - Professional report generated in Word including plots  

---

## 📊 Key Insights

- Identified most active users and their ordering patterns  
- Highlighted top-selling products and categories  
- Observed trends in ordering behavior across days of the week  

---

## 📝 Project Report

- A **Word document report** `Instacart_Project_Report_With_Images.docx` is generated as part of the project.  
- The report includes all methodology, results, visualizations, and conclusions.

---

## 💻 How to Run

1. Clone the repository:

```bash
git clone https://github.com/bhayanimahek/instacart-market-basket-analysis.git
```
2. Download the dataset from Kaggle:

3. Place all the CSV files in the same directory as this notebook.

4. Open the Jupyter Notebook Instacart_Analysis.ipynb and run all cells.

5. The Word report Instacart_Project_Report_With_Images.docx will be generated automatically in the folder.
