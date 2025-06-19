
This guide will help you install and configure planetscope-py for your development environment.

## System Requirements

### Minimum Requirements
- **Python**: 3.10 or higher
- **Operating System**: Windows, macOS, or Linux
- **RAM**: 4GB minimum, 8GB recommended for large datasets
- **Internet Connection**: Required for Planet API access
- **Planet API Key**: Valid credentials from Planet Labs

### Recommended Development Environment
- **Python**: 3.11+ for best performance
- **IDE**: VS Code, PyCharm, or Jupyter Lab
- **Virtual Environment**: conda or venv for dependency isolation

## Installation Methods

### Method 1: Standard Installation (Recommended)

```bash
# Install from PyPI (when available)
pip install planetscope-py
```

### Method 2: Development Installation

For developers who want to contribute or use the latest features:

```bash
# Clone the repository
git clone https://github.com/Black-Lights/planetscope-py.git
cd planetscope-py

# Create and activate virtual environment
python -m venv myvenv

# Activate virtual environment
# On Windows:
myvenv\Scripts\activate
# On macOS/Linux:
source myvenv/bin/activate

# Install in editable mode with development dependencies
pip install -e .
pip install -r requirements-dev.txt
```

### Method 3: Conda Installation

```bash
# 1. Create and activate the conda environment
conda create -n planetscope python=3.11 -y
conda activate planetscope

# 2. Install core packages via conda-forge
conda install -c conda-forge requests shapely pyproj numpy pandas pip -y

# 3. Clone and install the dev environment with pip (in editable mode)
git clone https://github.com/Black-Lights/planetscope-py.git
cd planetscope-py
pip install -e .[dev]

# 4. Install Jupyter (from conda-forge for better compatibility)
conda install -c conda-forge jupyter -y

# 5. Install ipykernel so this env appears as a kernel in Jupyter
python -m ipykernel install --user --name=planetscope --display-name "Python (planetscope)"

# 6. Run Jupyter Lab
jupyter lab

# 7. (Optional) To remove the Jupyter kernel only
# WARNING: This only removes the Jupyter kernel, not the conda env
# Run this only if you want to undo step 5
# jupyter kernelspec uninstall planetscope

```

## Dependency Overview

### Core Dependencies
| Package | Version | Purpose |
|---------|---------|---------|
| requests | ≥2.32.4 | HTTP client with session management |
| shapely | ≥2.1.0 | Geometric operations and validation |
| pyproj | ≥3.7.1 | Coordinate transformations and CRS handling |
| numpy | ≥2.2.0 | Numerical computations |
| pandas | ≥2.2.3 | Data manipulation and analysis |
| python-dateutil | ≥2.9.0 | Date parsing and operations |
| orjson | ≥3.10.0 | High-performance JSON processing |

### Development Dependencies
```bash
# Testing framework
pytest>=8.3.4
pytest-cov>=6.0.0

# Code quality
black>=24.12.0
flake8>=7.2.0
mypy>=1.13.0

# Documentation
sphinx>=8.1.3
sphinx-rtd-theme>=3.0.2
```

## Verification

### 1. Test Installation

```python
# Test basic import
import planetscope_py as psp
print(f"planetscope-py version: {psp.__version__}")

# Test core components
from planetscope_py import PlanetAuth, PlanetScopeConfig
print("✅ Core components imported successfully")
```

### 2. Run Test Suite

```bash
# Run all tests
python -m pytest tests/ -v

# Run with coverage report
python -m pytest tests/ --cov=planetscope_py --cov-report=html

# Expected output: 249/249 tests passing
```

### 3. Verify Dependencies

```python
# Check critical dependencies
try:
    import requests
    import shapely
    import pyproj
    import numpy
    import pandas
    print("✅ All core dependencies available")
except ImportError as e:
    print(f"❌ Missing dependency: {e}")
```

## Configuration Setup

### 1. Planet API Key

You'll need a Planet API key to use the library. Get yours from [[Planet Account Settings](https://www.planet.com/account/#/)](https://www.planet.com/account/#/).

### 2. Authentication Configuration

See the [[Authentication Guide](Authentication-Guide)] for detailed setup instructions.

## Development Environment Setup

### 1. IDE Configuration

**VS Code Settings** (`.vscode/settings.json`):
```json
{
    "python.defaultInterpreterPath": "./myvenv/bin/python",
    "python.testing.pytestEnabled": true,
    "python.testing.pytestArgs": ["tests/"],
    "python.linting.enabled": true,
    "python.linting.flake8Enabled": true,
    "python.formatting.provider": "black"
}
```

### 2. Pre-commit Hooks

```bash
# Install pre-commit hooks for code quality
pip install pre-commit
pre-commit install

# Run hooks manually
pre-commit run --all-files
```

### 3. Environment Variables

Create a `.env` file for development:
```bash
# Planet API Configuration
PL_API_KEY=your_planet_api_key_here

# Development Settings
PLANETSCOPE_LOG_LEVEL=DEBUG
PLANETSCOPE_MAX_RETRIES=3
```

## Troubleshooting

### Common Installation Issues

#### Issue: ImportError for shapely
```bash
# Solution: Install GEOS library
# Ubuntu/Debian:
sudo apt-get install libgeos-dev

# macOS:
brew install geos

# Windows:
# Use conda-forge channel
conda install -c conda-forge shapely
```

#### Issue: PyProj installation fails
```bash
# Solution: Install PROJ library
# Ubuntu/Debian:
sudo apt-get install libproj-dev

# macOS:
brew install proj

# Windows:
conda install -c conda-forge pyproj
```

#### Issue: NumPy compatibility warnings
```bash
# Solution: Ensure NumPy 2.x compatibility
pip install "numpy>=2.2.0"
pip install "pandas>=2.2.3"
```

### Verification Commands

```bash
# Check Python version
python --version  # Should be 3.10+

# Check pip version
pip --version

# Verify virtual environment
which python  # Should point to your venv

# Test core functionality
python -c "from planetscope_py import PlanetAuth; print('✅ Installation successful')"
```

### Performance Optimization

#### For Large Datasets
```bash
# Install optional performance packages
pip install numba  # JIT compilation
pip install dask   # Parallel processing
```

#### Memory Management
```python
# Configure for large ROI processing
import os
os.environ['PLANETSCOPE_MAX_ROI_AREA'] = '50000'  # 50,000 km²
```

## Next Steps

1. **Configure Authentication**: Follow the [[Authentication Guide](https://claude.ai/chat/Authentication-Guide)](Authentication-Guide)
2. **Explore Phase 1 Features**: See [[Phase 1: Foundation](https://claude.ai/chat/f2d0a1d7-f9da-44f6-be74-bdaf705b9d30)](Phase-1:-Foundation)
3. **Try Examples**: Check out [[Tutorials & Examples](https://claude.ai/chat/Tutorials-&-Examples)](Tutorials-&-Examples)
4. **[API Reference](https://claude.ai/chat/API-Reference)**: Browse the [API Reference](API-Reference)

## Support

If you encounter issues during installation:

1. **Check Requirements**: Ensure Python 3.10+ and all dependencies
2. **Review Logs**: Look for specific error messages
3. **GitHub Issues**: [[Report installation problems](https://github.com/Black-Lights/planetscope-py/issues)](https://github.com/Black-Lights/planetscope-py/issues)
4. **Community**: Join discussions in [[GitHub Discussions](https://github.com/Black-Lights/planetscope-py/discussions)](https://github.com/Black-Lights/planetscope-py/discussions)