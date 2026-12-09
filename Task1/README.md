# Task 1 – Data Cleaning and visualization

This task is part of the **Thiranex Data Science Internship**. It focuses on preparing an employee dataset for analysis and exploring the data using Python.

## Project Overview

The notebook uses the raw employee dataset to demonstrate common data-cleaning and exploratory data analysis (EDA) techniques. It produces a cleaned CSV file and visualizes selected employee attributes.

## Files

| File | Description |
|---|---|
| `Employees_raw_Data.csv` | Original employee dataset used as input. |
| `Task1.ipynb` | Jupyter Notebook containing the data-cleaning and visualization workflow. |
| `Cleaned_dataset.csv` | Cleaned dataset exported by the notebook. |

## Tools and Libraries

- Python
- Pandas – data loading, cleaning, transformation, and export
- Matplotlib – data visualization
- Jupyter Notebook – interactive development environment

## Data-Cleaning Steps

1. Loads the raw CSV file into a Pandas DataFrame.
2. Removes unnecessary columns: `performance_rating`, `city`, and `remote_work`.
3. Checks the dataset for missing values.
4. Fills missing `age` values with the median and missing `salary` values with the mean.
5. Removes rows with missing department values.
6. Trims whitespace and converts text values to lowercase.
7. Removes duplicate employees based on `emp_name`.
8. Detects and filters salary outliers using the Interquartile Range (IQR) method.
9. Converts `join_date` to a datetime type.
10. Applies one-hot encoding to the `department` column.
11. Exports the processed data as `Cleaned_dataset.csv`.

## Exploratory Data Analysis and Visualizations

The notebook creates four visualizations:

- **Department Distribution:** Bar chart showing employee counts across departments.
- **Salary Distribution:** Histogram showing the distribution of salaries.
- **Salary vs. Age:** Line plot exploring the relationship between employee age and salary.
- **Department-wise Salary vs. Age:** Scatter plot using different colors to distinguish departments.

## How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/Vishanthvs21/Thiranex_DataScience_Internship.git
   ```

2. Navigate to the Task1 folder:

   ```bash
   cd Thiranex_DataScience_Internship/Task1
   ```

3. Install the required libraries:

   ```bash
   pip install pandas matplotlib jupyter
   ```

4. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `Task1.ipynb` and run all cells from top to bottom.

**Note:** Keep `Employees_raw_Data.csv` in the same directory as the notebook. The notebook generates `Cleaned_dataset.csv` in that directory.

## Output

After running the notebook, you will have a cleaned employee dataset and the visualizations described above.

---

**Internship:** Thiranex Data Science Internship  
**Task:** 1 – Data Cleaning and Visualization
