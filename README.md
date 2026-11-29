# Data Analysis and Visualization Notebooks

This repository contains three introductory notebooks for working with Python in interactive environments, analyzing data with Pandas, and creating visualizations with Plotly.

## Notebooks

### [`getting_started_colab_gemini.ipynb`](./notebooks/getting_started_colab_gemini.ipynb)

A brief introduction to Google Colab and the Gemini assistant. It includes simple Python examples, such as displaying text and counting letters and vowels.

### [`getting_started_pandas.ipynb`](./notebooks/getting_started_pandas.ipynb)

Introduces a basic data analysis workflow with Pandas: loading and cleaning data, calculating statistics, creating derived columns, and grouping results. It also includes examples of correlation, plotting, a linear projection of solar generation, and a k-NN classification demonstration.

**Before running it on the virtual machine, upload the dataset [`energia_solar_consumption.csv`](./dataset/energia_solar_consumption.csv) from this repository.** The notebook currently uses the path `sample_data/orange_energia_solar_consumption_v11.csv`; if you upload the file with its original name or to a different folder, update the notebook's `dataset` variable to point to the correct location. Some cells also show an alternative for querying data from BigQuery.

### [`plotly_for_numpy_and_pandas.ipynb`](./notebooks/plotly_for_numpy_and_pandas.ipynb)

A practical guide to interactive visualization with Plotly and NumPy and Pandas data. It covers common charts—line, scatter, bar, histogram, map, and 3D plots—as well as customization, subplots, animations, interactivity, and exporting.

## Usage

Open the notebook you want to use in Google Colab or a Jupyter environment. In JupyterLab, install any dependencies specified by the notebook if they are not already available in your environment. For `getting_started_pandas.ipynb`, upload the dataset to the virtual machine first and configure its path.
