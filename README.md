# Power BI Sales Analytics Dashboard

This project demonstrates an end-to-end **Power BI sales analytics solution**
built with a **star schema data model** and **advanced DAX patterns**.

The main goal is to showcase analytical thinking, reusable DAX logic, and
dashboard design focused on decision-making rather than simple reporting.

---

## 📊 Data Model

**Star Schema**
- FactSales
- DimDate
- DimCustomer
- DimProduct
- DimSalesChannel

All relationships are **1:* (Dim → Fact)** with single-direction filtering.

---

## 🧠 Key DAX Concepts Used

- `CALCULATE` with `ALL` / `REMOVEFILTERS`
- Context-aware **percentage contribution**
- `RANKX` for dynamic ranking
- **Dynamic Top-N analysis** using What-If parameter
- Helper measures for visual-level filtering
- **Pareto analysis (%80 rule)**
- `VAR / RETURN` function-style DAX
- Business logic with `SWITCH(TRUE())`

---

## 📈 Dashboard Features

- KPI cards:
  - Total Sales
  - Total Quantity
  - Average Unit Price
  - Average Sales per Customer
  - High Performance Product Count
- Dynamic **Top-N Customer** analysis
- Customer performance matrix with ranking
- Monthly sales trend
- Pareto chart for customer/product contribution
- Interactive slicers (Date, Country, Channel, Product)

---

## 📂 Repository Structure

