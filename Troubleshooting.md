

Common issues and solutions for planetscope-py users. This guide covers installation problems, authentication issues, validation errors, and general troubleshooting strategies.

## Quick Diagnostics

### Run the Health Check

First, run this comprehensive diagnostic script:

```python
#!/usr/bin/env python3
"""planetscope-py health check and diagnostics"""

import sys

def run_diagnostics():
    print(" planetscope-py Health Check")
    print("=" * 50)
    
    # 1. Check Python version
    
    print(f"Python version: {sys.version}")
    if sys.version_info < (3, 10):
        print(" Python 3.10+ required")
        return False
    else:
        print(" Python version OK")
    
    # 2. Test imports
    try:
        import planetscope_py as psp
        print(f" planetscope-py v{psp.__version__} imported")
        
        from planetscope_py import PlanetAuth, PlanetScopeConfig
        from planetscope_py.utils import validate_geometry
        print(" Core components imported")
        
    except ImportError as e:
        print(f" Import error: {e}")
        return False
    
    # 3. Test dependencies
    try:
        import requests, shapely, pyproj, numpy, pandas
        print(" All dependencies available")
    except ImportError as e:
        print(f" Missing dependency: {e}")
        return False
    
    # 4. Test configuration
    try:
        config = PlanetScopeConfig()
        print(f" Configuration loaded: {config.base_url}")
    except Exception as e:
        print(f" Configuration error: {e}")
        return False
    
    # 5. Test authentication (if API key available)
    try:
        auth = PlanetAuth()
        print(f" Authentication configured: {auth.api_key}")
        
        # Test API connection (optional)
        session = auth.get_session()
        response = session.get("https://api.planet.com/data/v1/", timeout=10)
        print(f" API connection: {response.status_code}")
        
    except Exception as e:
        print(f"  Authentication: {e}")
        print("   (This is OK if you haven't set up your API key yet)")
    
    # 6. Test core functionality
    try:
        from planetscope_py.utils import validate_date_range
        start, end = validate_date_range("2025-01-01", "2025-12-31")
        print(" Core utilities working")
    except Exception as e:
        print(f" Utility error: {e}")
        return False
    
    print("\n Health check complete!")
    return True

if __name__ == "__main__":
    success = run_diagnostics()
    if not success:
        print("\n See troubleshooting guide: https://github.com/Black-Lights/planetscope-py/wiki/Troubleshooting")
    sys.exit(0 if success else 1)
```

## Installation Issues

### Problem: ImportError when importing planetscope_py

**Error:**
```
ImportError: No module named 'planetscope_py'
```

**Solutions:**

1. **Check installation:**
```bash
pip list | grep planetscope
# Should show: planetscope-py x.x.x
```

2. **Reinstall package:**
```bash
pip uninstall planetscope-py
pip install planetscope-py
```

3. **Virtual environment issues:**
```bash
# Ensure you're in the right environment
which python
which pip

# Activate virtual environment
source venv/bin/activate  # Linux/macOS
venv\Scripts\activate     # Windows
```

4. **Development installation:**
```bash
git clone https://github.com/Black-Lights/planetscope-py.git
cd planetscope-py
pip install -e .
```

### Problem: Shapely installation fails

**Error:**
```
ERROR: Failed building wheel for shapely
```

**Solutions:**

1. **Install GEOS library:**
```bash
# Ubuntu/Debian
sudo apt-get update
sudo apt-get install libgeos-dev

# macOS
brew install geos

# Windows - use conda
conda install -c conda-forge shapely
```

2. **Use conda-forge:**
```bash
conda install -c conda-forge shapely pyproj geopandas
```

3. **Pre-compiled wheels:**
```bash
pip install --upgrade pip
pip install shapely --no-cache-dir
```

### Problem: PyProj installation fails

**Error:**
```
ERROR: Failed building wheel for pyproj
```

**Solutions:**

1. **Install PROJ library:**
```bash
# Ubuntu/Debian
sudo apt-get install libproj-dev proj-data proj-bin

# macOS  
brew install proj

# Windows
conda install -c conda-forge pyproj
```

2. **Use pre-built wheels:**
```bash
pip install --upgrade pip setuptools wheel
pip install pyproj
```

### Problem: NumPy compatibility warnings

**Error:**
```
UserWarning: The NumPy module was recompiled...
```

**Solutions:**

1. **Update to NumPy 2.x:**
```bash
pip install "numpy>=2.2.0"
pip install "pandas>=2.2.3"
```

2. **Clean reinstall:**
```bash
pip uninstall numpy pandas
pip install numpy pandas
```

### Problem: Permission errors during installation

**Error:**
```
PermissionError: [Errno 13] Permission denied
```

**Solutions:**

1. **Use user installation:**
```bash
pip install --user planetscope-py
```

2. **Fix permissions:**
```bash
sudo chown -R $USER:$USER ~/.local/
```

3. **Use virtual environment:**
```bash
python -m venv venv
source venv/bin/activate
pip install planetscope-py
```

## Authentication Issues

### Problem: "No Planet API key found"

**Error:**
```
AuthenticationError: No Planet API key found. Please set PL_API_KEY environment variable, create ~/.planet.json config file, or pass api_key parameter.
```

**Solutions:**

1. **Set environment variable:**
```bash
# Linux/macOS
export PL_API_KEY="PLAKxxxxxxxxxxxxxxxxxxxxx"

# Windows Command Prompt
set PL_API_KEY=PLAKxxxxxxxxxxxxxxxxxxxxx

# Windows PowerShell
$env:PL_API_KEY="PLAKxxxxxxxxxxxxxxxxxxxxx"
```

2. **Create config file:**
```bash
echo '{"api_key": "PLAKxxxxxxxxxxxxxxxxxxxxx"}' > ~/.planet.json
```

3. **Pass directly:**
```python
from planetscope_py import PlanetAuth
auth = PlanetAuth(api_key="PLAKxxxxxxxxxxxxxxxxxxxxx")
```

4. **Verify API key format:**
```python
api_key = "your_key_here"
if not api_key.startswith("PLAK"):
    print(" Invalid API key format - should start with 'PLAK'")
```

### Problem: "Invalid Planet API key"

**Error:**
```
AuthenticationError: Invalid Planet API key
```

**Solutions:**

1. **Check API key validity:**
   - Visit [Planet Account Settings](https://www.planet.com/account/#/)
   - Verify your API key is active
   - Check for typos or extra spaces

2. **Test manually:**
```bash
curl -u "PLAKxxxxxxxxxxxxxxxxxxxxx:" https://api.planet.com/data/v1/
```

3. **Check account status:**
   - Ensure your Planet account is active
   - Verify subscription status
   - Check if key has been revoked

4. **Debug authentication:**
```python
import os
print(f"API key from env: {os.environ.get('PL_API_KEY', 'NOT SET')}")

from planetscope_py import PlanetAuth
try:
    auth = PlanetAuth()
    print(f"Detected key: {auth.api_key}")
except Exception as e:
    print(f"Auth error: {e}")
```

### Problem: Network connection issues

**Error:**
```
AuthenticationError: Failed to validate API key due to network error
```

**Solutions:**

1. **Check internet connection:**
```bash
ping api.planet.com
curl -I https://api.planet.com/data/v1/
```

2. **Check firewall/proxy:**
```python
import requests
try:
    response = requests.get("https://api.planet.com/data/v1/", timeout=10)
    print(f"Direct connection: {response.status_code}")
except Exception as e:
    print(f"Connection error: {e}")
```

3. **Configure proxy (if needed):**
```python
from planetscope_py import PlanetAuth
import os

# Set proxy environment variables
os.environ['HTTP_PROXY'] = 'http://proxy.company.com:8080'
os.environ['HTTPS_PROXY'] = 'http://proxy.company.com:8080'

auth = PlanetAuth()
```

### Problem: Configuration file issues

**Error:**
```
ConfigurationError: Failed to read API key from ~/.planet.json
```

**Solutions:**

1. **Check file format:**
```bash
cat ~/.planet.json
# Should be valid JSON
```

2. **Validate JSON:**
```python
import json
from pathlib import Path

config_path = Path.home() / ".planet.json"
print(f"Looking for config at: {config_path}")

with open(config_path, 'r') as f:
    try:
        config = json.load(f)
        print("✓ Valid JSON")
        print(f"API key present: {'api_key' in config}")
    except json.JSONDecodeError as e:
        print(f"✗ Invalid JSON: {e}")
```

3. **Fix permissions:**
```bash
chmod 600 ~/.planet.json
ls -la ~/.planet.json
# Should show: -rw------- (owner read/write only)
```

4. **Recreate config file:**
```bash
cat > ~/.planet.json << EOF
{
    "api_key": "PLAKxxxxxxxxxxxxxxxxxxxxx"
}
EOF
```

## Validation Errors

### Problem: Invalid geometry errors

**Error:**
```
ValidationError: Invalid geometry: Polygon must be closed
```

**Solutions:**

1. **Check polygon closure:**
```python
#  Bad: Not closed
coords = [[-122.5, 37.7], [-122.3, 37.7], [-122.3, 37.8], [-122.5, 37.8]]

#  Good: Closed (first == last)
coords = [[-122.5, 37.7], [-122.3, 37.7], [-122.3, 37.8], [-122.5, 37.8], [-122.5, 37.7]]
```

2. **Fix coordinate bounds:**
```python
#  Bad: Invalid longitude
coords = [[200, 40], [-120, 40], [-120, 50], [200, 50], [200, 40]]

#  Good: Valid coordinates
coords = [[-120, 40], [-110, 40], [-110, 50], [-120, 50], [-120, 40]]
```

3. **Validate geometry structure:**
```python
from planetscope_py.utils import validate_geometry

geometry = {
    "type": "Polygon",
    "coordinates": [coords]  # Note: coordinates is array of arrays
}

try:
    valid_geom = validate_geometry(geometry)
    print(" Geometry valid")
except ValidationError as e:
    print(f" Geometry error: {e.message}")
    print(f"Details: {e.details}")
```

### Problem: ROI too large

**Error:**
```
ValidationError: ROI area too large: 15000.00 km² > 10000 km²
```

**Solutions:**

1. **Reduce ROI size:**
```python
# Split large ROI into smaller pieces
from planetscope_py.utils import validate_roi_size

try:
    area = validate_roi_size(geometry)
    print(f"ROI area: {area:.2f} km²")
except ValidationError as e:
    print(f"ROI too large: {e.details}")
    # Consider splitting into multiple smaller ROIs
```

2. **Increase limit (if needed):**
```python
from planetscope_py import PlanetScopeConfig

config = PlanetScopeConfig()
config.set('max_roi_area_km2', 15000)  # Increase limit

from planetscope_py import PlanetAuth
auth = PlanetAuth(config=config)
```

3. **Check coordinate system:**
```python
# Ensure using geographic coordinates (lat/lon), not projected
# EPSG:4326 (WGS84) is expected
```

### Problem: Invalid date format

**Error:**
```
ValidationError: Invalid date format: 2025-13-01
```

**Solutions:**

1. **Use correct date format:**
```python
from planetscope_py.utils import validate_date_range

#  Good formats
start, end = validate_date_range("2025-01-01", "2025-12-31")
start, end = validate_date_range("2025-01-01T00:00:00Z", "2025-12-31T23:59:59Z")

#  Bad formats
# "2025-13-01"  # Invalid month
# "01-01-2025"  # Wrong order
# "2025/01/01"  # Wrong separator
```

2. **Use datetime objects:**
```python
from datetime import datetime
start_dt = datetime(2025, 1, 1)
end_dt = datetime(2025, 12, 31)
start, end = validate_date_range(start_dt, end_dt)
```

3. **Debug date parsing:**
```python
from planetscope_py.utils import validate_date_range
from planetscope_py.exceptions import ValidationError

try:
    result = validate_date_range("your_date", "your_end_date")
    print(f" Dates valid: {result}")
except ValidationError as e:
    print(f" Date error: {e.message}")
    expected_formats = e.details.get('expected_formats', [])
    print(f"Expected formats: {expected_formats}")
```

## Performance Issues

### Problem: Slow imports

**Symptoms:**
```python
import planetscope_py  # Takes several seconds
```

**Solutions:**

1. **Check dependency conflicts:**
```bash
pip check
# Should show no conflicts
```

2. **Update dependencies:**
```bash
pip install --upgrade planetscope-py
pip install --upgrade numpy pandas shapely
```

3. **Profile import time:**
```python
import time
start = time.time()
import planetscope_py
end = time.time()
print(f"Import time: {end - start:.2f} seconds")
```

### Problem: High memory usage

**Symptoms:**
- Out of memory errors
- Slow performance with large ROIs

**Solutions:**

1. **Monitor memory usage:**
```python
import psutil
import os

process = psutil.Process(os.getpid())
print(f"Memory usage: {process.memory_info().rss / 1024 / 1024:.1f} MB")
```

2. **Process in chunks:**
```python
# Instead of processing entire large ROI at once
# Split into smaller geographic chunks
```

3. **Optimize geometry:**
```python
from shapely.geometry import shape

# Simplify complex geometries
geom = shape(your_geometry)
simplified = geom.simplify(tolerance=0.001)  # Adjust tolerance as needed
```

### Problem: Slow validation

**Symptoms:**
- Geometry validation takes too long
- Multiple validations of same data

**Solutions:**

1. **Cache validation results:**
```python
from planetscope_py.utils import validate_geometry

#  Good: Validate once, reuse
validated_geom = validate_geometry(user_geometry)
area = validate_roi_size(validated_geom)
bounds = calculate_geometry_bounds(validated_geom)

#  Bad: Multiple validations
area = validate_roi_size(user_geometry)  # Validates internally
bounds = calculate_geometry_bounds(user_geometry)  # Validates again
```

2. **Skip unnecessary validations:**
```python
# If you're confident geometry is valid, you can skip validation
# (Not recommended for user input)
from shapely.geometry import shape
geom = shape(trusted_geometry)  # Direct conversion
```

## Development Issues

### Problem: Tests failing

**Error:**
```
FAILED tests/test_auth.py::test_authentication - AssertionError
```

**Solutions:**

1. **Run tests with verbose output:**
```bash
python -m pytest tests/ -v --tb=long
```

2. **Check test environment:**
```bash
# Ensure you're in the right directory
pwd  # Should be in planetscope-py root

# Check test dependencies
pip install -r requirements-dev.txt
```

3. **Run specific test modules:**
```bash
# Test individual components
python -m pytest tests/test_auth.py -v
python -m pytest tests/test_config.py -v
python -m pytest tests/test_utils.py -v
python -m pytest tests/test_exceptions.py -v
```

4. **Skip network-dependent tests:**
```bash
python -m pytest tests/ -v -m "not network"
```

5. **Check for environment conflicts:**
```bash
# Clear any conflicting environment variables
unset PL_API_KEY
python -m pytest tests/test_auth.py::test_no_api_key -v
```

### Problem: Import errors in development

**Error:**
```
ModuleNotFoundError: No module named 'planetscope_py'
```

**Solutions:**

1. **Install in development mode:**
```bash
pip install -e .
```

2. **Check PYTHONPATH:**
```bash
export PYTHONPATH="${PYTHONPATH}:$(pwd)"
python -c "import planetscope_py; print('OK')"
```

3. **Verify package structure:**
```bash
ls -la planetscope_py/
# Should contain __init__.py and other modules
```

### Problem: Type checking errors

**Error:**
```
mypy: error: Cannot find implementation or library stub
```

**Solutions:**

1. **Install type stubs:**
```bash
pip install types-requests types-setuptools
```

2. **Run mypy with specific config:**
```bash
mypy planetscope_py/ --ignore-missing-imports
```

3. **Check mypy configuration:**
```bash
cat mypy.ini  # or pyproject.toml
```

## API Communication Issues

### Problem: Rate limit errors

**Error:**
```
RateLimitError: Rate limit exceeded
```

**Solutions:**

1. **Check rate limit headers:**
```python
session = auth.get_session()
response = session.get("https://api.planet.com/data/v1/")
print(f"Rate limit remaining: {response.headers.get('X-RateLimit-Remaining')}")
print(f"Rate limit reset: {response.headers.get('X-RateLimit-Reset')}")
```

2. **Implement backoff:**
```python
import time
from planetscope_py.exceptions import RateLimitError

try:
    # Your API operations
    pass
except RateLimitError as e:
    retry_after = e.details.get('retry_after', 60)
    print(f"Rate limited. Waiting {retry_after} seconds...")
    time.sleep(retry_after)
    # Retry operation
```

3. **Reduce request frequency:**
```python
import time

# Add delays between requests
for item in items:
    response = session.get(f"https://api.planet.com/data/v1/items/{item}")
    time.sleep(0.1)  # 100ms delay
```

### Problem: Timeout errors

**Error:**
```
requests.exceptions.ReadTimeout: HTTPSConnectionPool...
```

**Solutions:**

1. **Increase timeout:**
```python
from planetscope_py import PlanetScopeConfig

config = PlanetScopeConfig()
config.set('timeouts', {
    'connect': 30.0,
    'read': 120.0
})
```

2. **Test connection:**
```bash
curl -I https://api.planet.com/data/v1/
```

3. **Check network stability:**
```python
import requests
import time

for i in range(5):
    try:
        start = time.time()
        response = requests.get("https://api.planet.com/data/v1/", timeout=10)
        end = time.time()
        print(f"Request {i+1}: {response.status_code} ({end-start:.2f}s)")
    except Exception as e:
        print(f"Request {i+1}: Failed - {e}")
    time.sleep(1)
```

### Problem: SSL/TLS errors

**Error:**
```
SSLError: [SSL: CERTIFICATE_VERIFY_FAILED]
```

**Solutions:**

1. **Update certificates:**
```bash
# macOS
/Applications/Python\ 3.x/Install\ Certificates.command

# Ubuntu/Debian
sudo apt-get update && sudo apt-get install ca-certificates

# Windows
# Use latest Python installer
```

2. **Check system time:**
```bash
date
# Ensure system time is correct
```

3. **Test SSL connection:**
```bash
openssl s_client -connect api.planet.com:443 -servername api.planet.com
```

## Configuration Issues

### Problem: Configuration not loading

**Error:**
```
ConfigurationError: Failed to load config file
```

**Solutions:**

1. **Check file existence:**
```bash
ls -la ~/.planet.json
```

2. **Validate JSON syntax:**
```bash
python -m json.tool ~/.planet.json
```

3. **Check file permissions:**
```bash
chmod 644 ~/.planet.json
```

4. **Debug configuration loading:**
```python
from planetscope_py import PlanetScopeConfig
import json

try:
    config = PlanetScopeConfig()
    print(" Default config loaded")
    
    # Test custom config
    with open('test_config.json', 'w') as f:
        json.dump({"api_key": "test", "max_retries": 5}, f)
    
    custom_config = PlanetScopeConfig('test_config.json')
    print(" Custom config loaded")
    
except Exception as e:
    print(f" Config error: {e}")
```

### Problem: Environment variables not recognized

**Solutions:**

1. **Check variable names:**
```bash
env | grep PLANETSCOPE
env | grep PL_API_KEY
```

2. **Test in Python:**
```python
import os
print(f"PL_API_KEY: {os.environ.get('PL_API_KEY', 'NOT SET')}")
print(f"PLANETSCOPE_LOG_LEVEL: {os.environ.get('PLANETSCOPE_LOG_LEVEL', 'NOT SET')}")
```

3. **Set variables correctly:**
```bash
# Linux/macOS - add to ~/.bashrc or ~/.zshrc
export PL_API_KEY="your_key_here"
export PLANETSCOPE_LOG_LEVEL="DEBUG"

# Windows - use setx for persistence
setx PL_API_KEY "your_key_here"
setx PLANETSCOPE_LOG_LEVEL "DEBUG"
```

## Debugging Strategies

### Enable Debug Logging

```python
import logging

# Enable debug logging
logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)

# Now run your planetscope-py operations
from planetscope_py import PlanetAuth
auth = PlanetAuth()  # Will show detailed logging
```

### Verbose Error Information

```python
from planetscope_py.exceptions import PlanetScopeError

try:
    # Your operation here
    pass
except PlanetScopeError as e:
    print(f"Error: {e.message}")
    print(f"Details: {e.details}")
    
    # Print full error context
    import traceback
    traceback.print_exc()
```

### Network Debugging

```python
import requests
from requests.adapters import HTTPAdapter
from requests.packages.urllib3.util.retry import Retry
import logging

# Enable requests debugging
logging.getLogger("requests.packages.urllib3").setLevel(logging.DEBUG)
logging.getLogger("requests.packages.urllib3.connectionpool").setLevel(logging.DEBUG)

# Create session with verbose logging
session = requests.Session()

# Test connection
response = session.get("https://api.planet.com/data/v1/")
print(f"Status: {response.status_code}")
print(f"Headers: {dict(response.headers)}")
```

### Component Testing

```python
def test_component(component_name, test_func):
    """Test individual components"""
    try:
        result = test_func()
        print(f" {component_name}: OK - {result}")
        return True
    except Exception as e:
        print(f" {component_name}: FAILED - {e}")
        return False

# Test each component
results = []
results.append(test_component("Import", lambda: __import__('planetscope_py')))
results.append(test_component("Config", lambda: PlanetScopeConfig().base_url))
results.append(test_component("Utils", lambda: validate_date_range("2025-01-01", "2025-12-31")))

print(f"\nPassed: {sum(results)}/{len(results)}")
```

## Getting Help

### Check Documentation
1. **GitHub Wiki**: [Complete documentation](https://github.com/Black-Lights/planetscope-py/wiki)
2. **API Reference**: [Function documentation](API-Reference)
3. **Examples**: [Tutorials & Examples](Tutorials-&-Examples)

### Report Issues
1. **GitHub Issues**: [Report bugs](https://github.com/Black-Lights/planetscope-py/issues)
2. **Discussions**: [Ask questions](https://github.com/Black-Lights/planetscope-py/discussions)

### Provide Information
When reporting issues, include:

```python
import sys
import planetscope_py as psp

print("=== System Information ===")
print(f"Python: {sys.version}")
print(f"Platform: {sys.platform}")
print(f"planetscope-py: {psp.__version__}")

print("\n=== Dependencies ===")
try:
    import requests; print(f"requests: {requests.__version__}")
    import shapely; print(f"shapely: {shapely.__version__}")
    import pyproj; print(f"pyproj: {pyproj.__version__}")
    import numpy; print(f"numpy: {numpy.__version__}")
    import pandas; print(f"pandas: {pandas.__version__}")
except ImportError as e:
    print(f"Missing: {e}")

print("\n=== Configuration ===")
try:
    config = psp.PlanetScopeConfig()
    print(f"Base URL: {config.base_url}")
    print(f"Rate limits: {config.rate_limits}")
except Exception as e:
    print(f"Config error: {e}")

print("\n=== Error Details ===")
# Include full error traceback and steps to reproduce
```

### Community Support
- **Stack Overflow**: Tag with `planetscope-py`
- **Reddit**: r/gis, r/remotesensing
- **Discord**: GIS and Remote Sensing communities

---

## Common Solutions Summary

| Problem | Quick Fix | Reference |
|---------|-----------|-----------|
| Import Error | `pip install -e .` | [Installation Issues](#installation-issues) |
| No API Key | `export PL_API_KEY="your_key"` | [Authentication Issues](#authentication-issues) |
| Invalid Geometry | Check polygon closure | [Validation Errors](#validation-errors) |
| Rate Limits | Add delays between requests | [API Communication Issues](#api-communication-issues) |
| SSL Errors | Update certificates | [API Communication Issues](#api-communication-issues) |
| Config Error | Validate JSON syntax | [Configuration Issues](#configuration-issues) |
| Test Failures | `pip install -r requirements-dev.txt` | [Development Issues](#development-issues) |

Remember: Most issues can be resolved by ensuring proper installation, valid API credentials, and correct input formats. When in doubt, run the diagnostic script at the top of this guide!