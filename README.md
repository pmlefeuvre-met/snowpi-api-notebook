# snowpi-api-notebook

Notebook to discover, download, and explore data from the
[SnowPI Data Portal](https://snowpi-dataportal.met.no).

## Set up Jupyter (Linux/Unix)

Choose either `uv` or Python's built-in `venv` with `pip`.

### Option 1: uv

```bash
uv venv .venv
source .venv/bin/activate
uv pip install jupyterlab ipykernel python-dotenv requests pandas matplotlib xarray "h5netcdf[h5py]"
```

### Option 2: venv and pip

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install jupyterlab ipykernel python-dotenv requests pandas matplotlib xarray "h5netcdf[h5py]"
```

### Option 3: venv and pip

```bash
conda create -n snowpi -c conda-forge --override-channels \
python jupyterlab ipykernel python-dotenv requests pandas matplotlib xarray h5netcdf h5py
conda activate snowpi
```

### Credentials
Copy `.env.example` to `.env` in the repository root, then replace the
placeholder values with your API credentials `CLIENT_ID` and `CLIENT_SECRET`:

```bash
cp .env.example .env
```

`.env` is excluded from version control; `.env.example` is safe to share. Keep
actual credentials private. The notebook loads the variables from `.env` when
it starts.

### Start Jupyter notebook
After either uv/pip option, register and start the Jupyter kernel:

```bash
python -m ipykernel install --user --name snowpi-api --display-name "Python (snowpi-api)"
jupyter lab
```

Open `advanced-user-guide.ipynb` and select the **Python (snowpi-api)** kernel. You
will need a SnowPI API client ID and secret from the portal operator. The
notebook reads them from `.env`; do not save credentials in notebook cells or
commit notebook outputs containing secrets.

To download every visible variable for a site and plot values, QC flags and
potential gaps, open `advanced-download-full-site.ipynb`. It saves JSON and plot
files under the gitignored `downloads/` directory, and can combine the data
into wide CSV and NetCDF files.

For short Python `requests` examples, open `simple-python-examples.ipynb`. For
curl without Python HTTP code, open `simple-curl-examples.ipynb`. Its Bash cell
requires `curl`; its separate setup cell uses the IPython dotenv extension to
load `.env` for the Bash cells.

### R example

For `simple-r-examples.ipynb`, install R (version 4.1 or later) and, with
the Jupyter environment activated, install `httr2` and the R kernel into a
writable R library:

```bash
Rscript -e 'install.packages(c("httr2", "IRkernel"), repos = "https://cloud.r-project.org")'
Rscript -e 'IRkernel::installspec(name = "snowpi-r", displayname = "R (snowpi)")'
```

Restart Jupyter if it was already running, then select **R (snowpi)** for the
notebook. R reads the same `.env` file using `readRenviron()`.
