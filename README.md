## Manufacturing Defect Analysis & Cost Prioritization

This project analyzes manufacturing defect data and produces a prioritized cost report to support quality improvement decisions.

The focus of the project is not on extracting real-world insights from the dataset (which is synthetic), but on demonstrating a complete analytical workflow used in real production environments.

---

## About Dataset
This dataset contains simulated data related to manufacturing defects observed during quality control processes. It includes information such as defect type, detection date, location within the product, severity level, inspection method used, and repair costs. This dataset can be used for analyzing defect patterns, improving quality control processes, and assessing the impact of defects on product quality and production costs.

Columns:

- defect_id: Unique identifier for each defect.
- product_id: Identifier for the product associated with the defect.
- defect_type: Type or category of the defect (e.g., cosmetic, functional, structural).
- defect_description: Description of the defect.
- defect_date: Date when the defect was detected.
- defect_location: Location within the product where the defect was found (e.g., surface, component).
- severity: Severity level of the defect (e.g., minor, moderate, critical).
- inspection_method: Method used to detect the defect (e.g., visual inspection, automated testing).
- repair_action: Action taken to repair or address the defect.
- repair_cost: Cost incurred to repair the defect (in local currency).


### Project Goals

- Aggregate defect data using SQL and pandas  
- Identify defect types responsible for the largest share of repair costs  
- Apply Pareto analysis to prioritize quality improvement efforts  
- Generate a final defect cost priority report  

---

### Workflow

1. Load and clean raw defect data  
2. Store and query data using SQL  
3. Perform exploratory data analysis (EDA)  
4. Aggregate repair costs by defect type  
5. Compute cumulative cost distribution (Pareto principle)  
6. Produce a final prioritized defect report  

---

### Final Output

The project generates a **Defect Cost Priority Report** containing:

- defect type  
- total repair cost  
- defect count  
- average repair cost  
- cumulative cost percentage  
- priority flag (top cost contributors)

This report represents the final business-ready artifact of the analysis.

---

### Tech Stack

- Python  
- Pandas  
- SQL (SQLite)  
- Matplotlib  

---

### Notes

The dataset used in this project is synthetic.  
Therefore, the objective of the analysis is to demonstrate a realistic data analytics pipeline rather than derive real manufacturing conclusions.