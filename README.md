# 🛒 Zepto E-Commerce SQL Data Analysis Project

## 📌 Project Overview

This project simulates how **data analysts in e-commerce/retail** use SQL to explore and clean messy catalog data, and generate actionable insights.

We will:

✅ Set up a real-world e-commerce inventory database

✅ Perform **Exploratory Data Analysis (EDA)**

✅ Clean the dataset (fix nulls, remove invalid values, convert paise → rupees)

✅ Write **business-driven SQL queries** for revenue, pricing, stock & more

---

## 📁 Dataset Overview

The dataset was sourced from [Kaggle](https://www.kaggle.com/datasets/simpleaditya/zepto-products-dataset) and was originally scraped from Zepto’s official product listings.
It mimics what you’d typically encounter in a real-world e-commerce inventory system.

Each row represents a unique SKU (Stock Keeping Unit).
Same product may appear multiple times with different **package sizes, weights, discounts, or categories**.

### 🧾 Columns:

* **sku\_id** → Unique identifier (Synthetic Primary Key)
* **name** → Product name
* **category** → Product category (Fruits, Snacks, Beverages, etc.)
* **mrp** → Maximum Retail Price (₹, converted from paise)
* **discountPercent** → Discount applied on MRP
* **discountedSellingPrice** → Final price after discount (₹)
* **availableQuantity** → Inventory count
* **weightInGms** → Product weight in grams
* **outOfStock** → Boolean (true/false)
* **quantity** → Units per package

---

## 🔧 Project Workflow

### 1. Database & Table Creation

```sql
CREATE TABLE zepto (
  sku_id SERIAL PRIMARY KEY,
  category VARCHAR(120),
  name VARCHAR(150) NOT NULL,
  mrp NUMERIC(8,2),
  discountPercent NUMERIC(5,2),
  availableQuantity INTEGER,
  discountedSellingPrice NUMERIC(8,2),
  weightInGms INTEGER,
  outOfStock BOOLEAN,
  quantity INTEGER
);
```

---

### 2. Data Import

**Using SQL \copy (MYSQL):**

```sql
\copy zepto(category, name, mrp, discountPercent, availableQuantity,
            discountedSellingPrice, weightInGms, outOfStock, quantity)
FROM './data/zepto_v2.csv'
WITH (FORMAT csv, HEADER true, DELIMITER ',', QUOTE '"', ENCODING 'UTF8');
```

> ⚠️ Make sure CSV is saved as **UTF-8**.

---

### 3. 🔍 Data Exploration (EDA)

* Count total records
* Check null values
* List distinct categories
* Compare **in-stock vs out-of-stock** items
* Identify duplicate products

---

### 4. 🧹 Data Cleaning

* Remove rows with invalid prices (`mrp = 0` or `discountedSellingPrice = 0`)
* Convert `mrp` and `discountedSellingPrice` from **paise → rupees**

---

### 5. 📊 Business Insights

✔️ Top 10 products by discount %

✔️ High-MRP products out of stock

✔️ Revenue potential by category

✔️ Expensive products (MRP > ₹500) with low discounts

✔️ Top 5 categories with highest average discount

✔️ Price per gram → Value for money

✔️ Inventory segmentation by weight (Low, Medium, Bulk)

✔️ Total inventory weight per category

