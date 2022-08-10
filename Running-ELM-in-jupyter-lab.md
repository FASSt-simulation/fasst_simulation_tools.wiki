Instructions for running ELM Docker within a Jupyter-Lab Notebook

#### Steps to get up and running

Step 1. Create a new miniconda environment

e.g. ``` conda create -n ngee python=3.9 ```

then activate ```conda activate ngee```

Step 2. Install Python packages

First install jupyter-lab
https://jupyter.org/install

``` pip install jupyterlab ```

```
conda install --quiet --yes \
'matplotlib' \
'plotly' \
'dask' \
'pandas' \
'xarray' \
'geopandas'
```

```
conda install --quiet --yes -c conda-forge \
'nc-time-axis' \
'netCDF4'
```

Step 3. Run jupyter-lab

```jupyter-lab```
