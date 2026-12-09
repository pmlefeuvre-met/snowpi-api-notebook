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

Create a `.env` file in the repository root with your API credentials:

```dotenv
CLIENT_ID=your-client-id
CLIENT_SECRET=your-client-secret
```

`.env` is excluded from version control. Keep the actual credentials private.
The notebook loads these variables when it starts.

After either option, register and start the Jupyter kernel:

```bash
python -m ipykernel install --user --name snowpi-api --display-name "Python (snowpi-api)"
jupyter lab
```

Open `api-user-guide.ipynb` and select the **Python (snowpi-api)** kernel. You
will need a SnowPI API client ID and secret from the portal operator. The
notebook reads them from `.env`; do not save credentials in notebook cells or
commit notebook outputs containing secrets.
