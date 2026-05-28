# Blinkit Sales Analysis Project

This project analyzes Blinkit grocery sales data with Python. The notebook explores item categories, fat-content labels, outlet details, visibility, sales, and ratings to understand sales patterns across products and outlet types.

## Files

- `blinkit_analysis_project.ipynb` - Jupyter notebook with data loading, cleaning, exploratory analysis, and visualizations.
- `blinkit_data.csv` - Dataset used by the notebook.
- `requirements.txt` - Python packages used in the project.

## Dataset Columns

The dataset includes item and outlet attributes such as `Item Fat Content`, `Item Identifier`, `Item Type`, `Outlet Establishment Year`, `Outlet Identifier`, `Outlet Location Type`, `Outlet Size`, `Outlet Type`, `Item Visibility`, `Item Weight`, `Sales`, and `Rating`.

## How To Run

1. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

2. Open `blinkit_analysis_project.ipynb` in Jupyter Notebook, JupyterLab, Google Colab, or VS Code.
3. If running locally, update any `/content/blinkit_data.csv` path in the notebook to `blinkit_data.csv`.
4. Run the notebook cells from top to bottom.

## Project Highlights

- Loads and inspects the Blinkit sales dataset.
- Checks dataset shape, columns, data types, and unique values.
- Cleans inconsistent category labels.
- Uses pandas, matplotlib, and seaborn for exploratory data analysis.
- Studies sales behavior by item type, outlet type, outlet size, and rating.
