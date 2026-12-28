# Café Sales Exploratory Data Analysis

This Python notebook cleans and explores 10,000 synthetic café transactions. It inspects missing and invalid values, converts numeric and date fields, and visualizes items sold, spending by item, payment methods, and in-store versus takeaway transactions.

## Run the notebook

From the repository folder, install the dependencies and open JupyterLab.

```sh
python -m pip install -r requirements.txt jupyterlab
python -m jupyter lab
```

Open `Python_Project.ipynb` and run the cells in order. The notebook reads `cafe_sales_data.csv` from the same folder.

In Google Colab, open `Python_Project.ipynb` from GitHub, upload `cafe_sales_data.csv` using the Files sidebar, and run all cells.

## Dataset

The source is Ahmed Mohamed's [Cafe Sales - Dirty Data for Cleaning Training](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training), shared under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). This project's working copy uses day-month-year dates and is included as `cafe_sales_data.csv` under the same license.
