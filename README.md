# Mean-Variance-Standard Deviation Calculator

This project is part of the **Data Analysis with Python** certification by **freeCodeCamp**. It focuses on utilizing **NumPy** to create a tool that processes 3 x 3 matrices and performs comprehensive statistical analysis across different dimensions.

## Functionality

The core logic of the calculator is designed to provide detailed insights into the data structure:

### 1. Matrix Transformation
* **Input Handling**: Accepts a flat list of 9 integers.
* **Reshaping**: Converts the 1D list into a 2D **NumPy array** (3x3 matrix) to enable axis-based calculations.

### 2. Statistical Analysis
The function computes the following metrics for the rows (**axis 1**), columns (**axis 0**), and the **flattened** matrix:
* **Mean**, **Variance**, and **Standard Deviation**.
* **Maximum** and **Minimum** values.
* **Sum** of all elements.

### 3. Data Formatting
* **Output Structure**: All results are returned in a standardized Python dictionary.

### 4. Error Handling
* **ValueError**: If the input list contains fewer or more than 9 elements, the function raises an exception with the specific message: `"List must contain nine numbers."`

## Testing
* **Testing**: Unit tests are provided in `test_module.py` and can be run via `main.py` to ensure all results are accurate.

