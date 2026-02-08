## Quick Install

If you already have napari running in a Python >= 3.10 environment:

    pip install napari-chatgpt

Then start napari with the Omega plugin:

    napari -w napari-chatgpt

Or install from within napari via **Plugins > Install/Uninstall Plugins** and search for `napari-chatgpt`.

---

## Full Installation by Operating System

Choose the instructions for your platform. All methods require **Python 3.10 or newer**.

### Linux (Ubuntu / Debian / Fedora)

The simplest approach is pip in a virtual environment:

```bash
# Create and activate a virtual environment
python3 -m venv ~/omega-env
source ~/omega-env/bin/activate

# Install napari and Omega
pip install "napari[all]" napari-chatgpt

# Start Omega
napari -w napari-chatgpt
```

**Ubuntu UI tip:** Prevent the "application not responding" popup while Omega is thinking:

    gsettings set org.gnome.mutter check-alive-timeout 60000

### macOS (Apple Silicon: M1/M2/M3/M4)

On Apple Silicon, **conda-forge is recommended** for napari because it provides native ARM builds of Qt and other binary dependencies:

```bash
# Install miniforge (if you don't have conda yet)
# Download from: https://github.com/conda-forge/miniforge

# Create environment
conda create -y -n omega -c conda-forge python=3.11
conda activate omega

# Install napari via conda (important for Apple Silicon!)
conda install -c conda-forge napari pyqt

# Install Omega via pip
pip install napari-chatgpt

# Start Omega
napari -w napari-chatgpt
```

### macOS (Intel)

Either conda or pip works fine on Intel Macs:

```bash
# Option A: pip with venv
python3 -m venv ~/omega-env
source ~/omega-env/bin/activate
pip install "napari[all]" napari-chatgpt

# Option B: conda
conda create -y -n omega -c conda-forge python=3.11
conda activate omega
pip install "napari[all]" napari-chatgpt
```

### Windows

#### Option A: pip with venv

Command Prompt:
```cmd
python -m venv %USERPROFILE%\omega-env
%USERPROFILE%\omega-env\Scripts\activate
pip install "napari[all]" napari-chatgpt
```

PowerShell:
```powershell
python -m venv $env:USERPROFILE\omega-env
& $env:USERPROFILE\omega-env\Scripts\Activate.ps1
pip install "napari[all]" napari-chatgpt
```

#### Option B: conda (recommended if you have Anaconda/Miniconda)

```
conda create -y -n omega -c conda-forge python=3.11
conda activate omega
pip install "napari[all]" napari-chatgpt
```

Then start Omega:

    napari -w napari-chatgpt

---

## Alternative: Install from napari's Plugin Manager

If you already have napari installed:

1. Open napari
2. Go to **Plugins > Install/Uninstall Plugins**:

<img width="361" alt="Plugin menu" src="https://github.com/royerlab/napari-chatgpt/assets/1870994/9c5351ce-e0df-4b27-9c89-bbe2364920d0">

3. Search for `napari-chatgpt` and click **Install**:

<img width="792" alt="Plugin install" src="https://github.com/royerlab/napari-chatgpt/assets/1870994/432f81b5-9293-4e92-9e1f-0fa5e15e4b64">

---

## Python Environment Managers

Any Python environment manager that supports Python >= 3.10 works. Here are the most common options:

| Tool | Best for | Notes |
|------|----------|-------|
| **[venv](https://docs.python.org/3/library/venv.html)** | Linux, Intel Mac | Built into Python, simplest option |
| **[conda](https://docs.conda.io/) / [miniforge](https://github.com/conda-forge/miniforge)** | Apple Silicon, GPU setups | Best for binary dependencies like Qt on ARM |
| **[uv](https://docs.astral.sh/uv/)** | Fast installs | Modern, very fast pip alternative |
| **[pixi](https://pixi.sh/)** | Conda replacement | Modern conda-compatible manager |
| **[hatch](https://hatch.pypa.io/)** | Development | Used by napari-chatgpt for development |

**Key rule:** On Apple Silicon Macs, use conda/miniforge to install napari itself (for native Qt), then pip for napari-chatgpt. On all other platforms, pip in a venv works great.

---

## Development Install

For contributors:

```bash
git clone https://github.com/royerlab/napari-chatgpt.git
cd napari-chatgpt
make setup    # installs with dev deps + pre-commit hooks
make test     # run tests
make check    # format + lint
```

Or use [hatch](https://hatch.pypa.io/) directly:

```bash
hatch test        # run tests
hatch run black   # format code
```

---

## Requirements

- **Python >= 3.10** (required)
- **LiteMind >= 2026.2.1** (installed automatically)
- An API key from at least one LLM provider -- see [[API Keys|APIKeys]]

## Segmentation Tools

Cellpose, StarDist, and the built-in Classic segmentation method are available within Omega.
See [[Segmentation Tools|SegmentationTool]] for details.
