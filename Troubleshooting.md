# Troubleshooting

Common issues and solutions for planetscope-py users. This guide covers installation problems, authentication issues, validation errors, API communication problems, and general troubleshooting strategies.

## Quick Navigation

| Issue Category | Common Problems | Quick Solutions |
|---------------|-----------------|-----------------|
| [Installation Issues](#installation-issues) | ImportError, dependency conflicts, permission errors | `pip install -e .`, virtual environments |
| [Authentication Issues](#authentication-issues) | No API key, invalid key, network errors | Set `PL_API_KEY`, check ~/.planet.json |
| [Validation Errors](#validation-errors) | Invalid geometry, ROI too large, date format | Fix polygon closure, reduce area, correct dates |
| [Planet API Communication](#planet-api-communication-issues) | Rate limits, no results, circuit breaker | Automatic rate limiting, adjust search criteria |
| [Performance Issues](#performance-issues) | Slow searches, high memory usage | Batch processing, filter scenes early |
| [Configuration Issues](#configuration-issues) | Config not loading, environment variables | Validate JSON, check variable names |
| [Development Issues](#development-issues) | Test failures, import errors, type checking | Install dev requirements, development mode |
| [Advanced Troubleshooting](#advanced-troubleshooting) | Debug logging, profiling, system requirements | Enable debug mode, performance monitoring |

## Quick Diagnostics

### Run the Health Check

First, run this comprehensive diagnostic script:

```python
#!/usr/bin/env python3
"""planetscope-py health check and diagnostics"""

import sys

def run_diagnostics():
    print("planetscope-py Health Check")
    print("=" * 50)
    
    # 1. Check Python version
    print(f"Python version: {sys.version}")
    if sys.version_info < (3, 10):
        print("ERROR: Python 3.10+ required")
        return False
    else:
        print("SUCCESS: Python version OK")
    
    # 2. Test imports
    try:
        import planetscope_py as psp
        print(f"SUCCESS: planetscope-py v{psp.__version__} imported")
        
        from planetscope_py import PlanetAuth, PlanetScopeConfig, PlanetScopeQuery, MetadataProcessor
        from planetscope_py.utils import validate_geometry
        print("SUCCESS: Core components imported")
        
    except ImportError as e:
        print(f"ERROR: Import error: {e}")
        return False
    
    # 3. Test dependencies
    try:
        import requests, shapely, pyproj, numpy, pandas
        print("SUCCESS: All dependencies available")
    except ImportError as e:
        print(f"ERROR: Missing dependency: {e}")
        return False
    
    # 4. Test configuration
    try:
        config = PlanetScopeConfig()
        print(f"SUCCESS: Configuration loaded: {config.base_url}")
    except Exception as e:
        print(f"ERROR: Configuration error: {e}")
        return False
    
    # 5. Test authentication (if API key available)
    try:
        auth = PlanetAuth()
        print(f"SUCCESS: Authentication configured: {auth.api_key}")
        
        # Test API connection (optional)
        session = auth.get_session()
        response = session.get("https://api.planet.com/data/v1/", timeout=10)
        print(f"SUCCESS: API connection: {response.status_code}")
        
    except Exception as e:
        print(f"WARNING: Authentication: {e}")
        print("         (This is OK if you haven't set up your API key yet)")
    
    # 6. Test core functionality
    try:
        from planetscope_py.utils import validate_date_range
        start, end = validate_date_range("2025-01-01", "2025-12-31")
        print("SUCCESS: Core utilities working")
    except Exception as e:
        print(f"ERROR: Utility error: {e}")
        return False
    
    # 7. Test Planet API integration
    try:
        query = PlanetScopeQuery()
        print("SUCCESS: Query system initialized")
        
        processor = MetadataProcessor()
        print("SUCCESS: Metadata processor initialized")
        
    except Exception as e:
        print(f"ERROR: API integration error: {e}")
        return False
    
    print("\nHealth check complete!")
    return True

if __name__ == "__main__":
    success = run_diagnostics()
    if not success:
        print("\nSee troubleshooting guide: https://github.com/Black-Lights/planetscope-py/wiki/Troubleshooting")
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
    print("ERROR: Invalid API key format - should start with 'PLAK'")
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

## Validation Errors

### Problem: Invalid geometry errors

**Error:**
```
ValidationError: Invalid geometry: Polygon must be closed
```

**Solutions:**

1. **Check polygon closure:**
```python
# Bad: Not closed
coords = [[-122.5, 37.7], [-122.3, 37.7], [-122.3, 37.8], [-122.5, 37.8]]

# Good: Closed (first == last)
coords = [[-122.5, 37.7], [-122.3, 37.7], [-122.3, 37.8], [-122.5, 37.8], [-122.5, 37.7]]
```

2. **Fix coordinate bounds:**
```python
# Bad: Invalid longitude
coords = [[200, 40], [-120, 40], [-120, 50], [200, 50], [200, 40]]

# Good: Valid coordinates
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
    print("SUCCESS: Geometry valid")
except ValidationError as e:
    print(f"ERROR: Geometry error: {e.message}")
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
from planetscope_py.utils import calculate_area_km2

area = calculate_area_km2(geometry)
print(f"ROI area: {area:.2f} km²")

if area > 25000:  # Default limit
    print("Consider splitting into multiple smaller ROIs")
```

2. **Increase limit (if needed):**
```python
from planetscope_py import PlanetScopeConfig

config = PlanetScopeConfig()
config.set('max_roi_area_km2', 50000)  # Increase limit

from planetscope_py import PlanetScopeQuery
query = PlanetScopeQuery(config=config.to_dict())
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

# Good formats
start, end = validate_date_range("2025-01-01", "2025-12-31")
start, end = validate_date_range("2025-01-01T00:00:00Z", "2025-12-31T23:59:59Z")

# Bad formats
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

## Planet API Communication Issues

### Problem: Rate limit errors

**Error:**
```
RateLimitError: Rate limit exceeded for search endpoint
```

**Solutions:**

1. **Check rate limit status:**
```python
from planetscope_py import PlanetScopeQuery

query = PlanetScopeQuery()
status = query.rate_limiter.get_current_rate_status()

for endpoint, info in status.items():
    print(f"{endpoint}: {info['current_rate']:.1f}/{info['limit']} req/min")
    print(f"  Capacity used: {info['capacity_used']:.1%}")
```

2. **Wait for capacity:**
```python
# Automatic rate limiting (built-in)
query = PlanetScopeQuery()
results = query.search_scenes(...)  # Automatically waits if needed

# Manual capacity check
query.rate_limiter.wait_for_capacity("search", required_capacity=0.8)
```

3. **Monitor performance:**
```python
metrics = query.rate_limiter.get_performance_metrics()
print(f"Total requests: {metrics['total_requests']}")
print(f"Average response time: {metrics['average_response_time']:.2f}s")
```

### Problem: Scene search returns no results

**Error:**
```
No scenes found for specified criteria
```

**Solutions:**

1. **Check search parameters:**
```python
# Too restrictive filters
results = query.search_scenes(
    geometry=geometry,
    start_date="2025-01-01",
    end_date="2025-01-02",  # Very narrow date range
    cloud_cover_max=0.01,   # Very low cloud cover
    sun_elevation_min=60    # Very high sun elevation
)

# More reasonable filters
results = query.search_scenes(
    geometry=geometry,
    start_date="2025-01-01",
    end_date="2025-01-31",  # Wider date range
    cloud_cover_max=0.3,    # More lenient cloud cover
    sun_elevation_min=30    # Lower sun elevation
)
```

2. **Verify geometry coverage:**
```python
from planetscope_py.utils import calculate_area_km2

area = calculate_area_km2(geometry)
print(f"Search area: {area:.2f} km²")

# Check if geometry is in expected location
if geometry["type"] == "Point":
    coords = geometry["coordinates"]
    print(f"Search location: {coords[1]:.4f}°N, {coords[0]:.4f}°E")
```

3. **Debug search parameters:**
```python
# Get detailed search information
results = query.search_scenes(
    geometry=geometry,
    start_date="2025-01-01",
    end_date="2025-01-31"
)

print(f"Search parameters: {results.get('search_params', {})}")
print(f"Total scenes found: {len(results.get('features', []))}")
```

### Problem: Circuit breaker errors

**Error:**
```
APIError: Circuit breaker is OPEN - too many recent failures
```

**Solutions:**

1. **Check circuit breaker status:**
```python
from planetscope_py.rate_limiter import RetryableSession

session = RetryableSession()
cb_state = session.circuit_breaker.state
print(f"Circuit breaker state: {cb_state}")

if cb_state != "CLOSED":
    print("Circuit breaker is protecting system from failures")
    print("Wait for automatic recovery or reset manually")
```

2. **Manual reset:**
```python
session.circuit_breaker.reset()
print("Circuit breaker manually reset")
```

3. **Check underlying issues:**
```python
# Test basic connectivity
import requests
try:
    response = requests.get("https://api.planet.com/data/v1/", timeout=10)
    print(f"API reachable: {response.status_code}")
except Exception as e:
    print(f"API connectivity issue: {e}")
```

### Problem: Metadata processing errors

**Error:**
```
ValidationError: Error extracting scene metadata
```

**Solutions:**

1. **Check scene structure:**
```python
from planetscope_py import MetadataProcessor

processor = MetadataProcessor()

# Debug individual scene
scene = results['features'][0]
print(f"Scene keys: {list(scene.keys())}")
print(f"Properties keys: {list(scene.get('properties', {}).keys())}")

try:
    metadata = processor.extract_scene_metadata(scene)
    print("Metadata extraction successful")
except Exception as e:
    print(f"Metadata extraction failed: {e}")
```

2. **Handle missing fields gracefully:**
```python
# The system provides safe defaults for missing fields
for scene in results['features']:
    try:
        metadata = processor.extract_scene_metadata(scene)
        suitability = metadata.get('suitability', 'unknown')
        print(f"Scene {metadata['scene_id']}: {suitability}")
    except Exception as e:
        print(f"Failed to process scene: {e}")
        continue
```

## Performance Issues

### Problem: Slow scene searches

**Symptoms:**
- Search queries taking >30 seconds
- Timeouts during large area searches

**Solutions:**

1. **Optimize search parameters:**
```python
# Instead of very large polygons
large_polygon = {
    "type": "Polygon", 
    "coordinates": [very_large_coordinates]
}

# Use smaller regions or points
point_search = {
    "type": "Point",
    "coordinates": [center_lon, center_lat]
}

# Or split into smaller polygons
smaller_polygons = split_large_geometry(large_polygon)
```

2. **Use batch processing:**
```python
# For multiple locations
locations = [location1, location2, location3, ...]

# Batch search is more efficient than individual calls
batch_results = query.batch_search(
    geometries=locations,
    start_date="2025-01-01",
    end_date="2025-01-31"
)
```

3. **Monitor request performance:**
```python
import time

start_time = time.time()
results = query.search_scenes(...)
end_time = time.time()

print(f"Search completed in {end_time - start_time:.2f} seconds")
print(f"Found {len(results['features'])} scenes")
```

### Problem: High memory usage

**Symptoms:**
- Out of memory errors
- Slow performance with large scene collections

**Solutions:**

1. **Process scenes in batches:**
```python
# Instead of processing all scenes at once
all_scenes = results['features']  # Could be 1000+ scenes

# Process in smaller batches
batch_size = 50
for i in range(0, len(all_scenes), batch_size):
    batch = all_scenes[i:i+batch_size]
    
    assessment = processor.assess_coverage_quality(
        scenes=batch,
        target_geometry=geometry
    )
    
    # Process results immediately
    print(f"Batch {i//batch_size + 1}: {assessment['total_scenes']} scenes")
```

2. **Filter scenes early:**
```python
# Apply filters before metadata processing
filtered_scenes = query.filter_scenes_by_quality(
    scenes=results['features'],
    min_quality=0.8,
    max_cloud_cover=0.1
)

# Process only filtered scenes
assessment = processor.assess_coverage_quality(scenes=filtered_scenes)
```

## Configuration Issues

### Problem: Configuration not loading

**Error:**
```
ConfigurationError: Failed to load config file
```

**Solutions:**

1. **Check file existence and format:**
```bash
ls -la ~/.planet.json
cat ~/.planet.json
python -m json.tool ~/.planet.json  # Validate JSON
```

2. **Validate configuration:**
```python
from planetscope_py import PlanetScopeConfig
import json

try:
    config = PlanetScopeConfig()
    print("Default config loaded successfully")
    print(f"Base URL: {config.base_url}")
    print(f"Rate limits: {config.rate_limits}")
    
except Exception as e:
    print(f"Config error: {e}")
```

3. **Create valid configuration:**
```bash
cat > ~/.planet.json << EOF
{
    "api_key": "PLAKxxxxxxxxxxxxxxxxxxxxx"
}
EOF

chmod 600 ~/.planet.json
```

### Problem: Environment variables not recognized

**Solutions:**

1. **Check variable names and values:**
```bash
env | grep PL_API_KEY
env | grep PLANETSCOPE
```

2. **Test in Python:**
```python
import os
print(f"PL_API_KEY: {os.environ.get('PL_API_KEY', 'NOT SET')}")
print(f"PLANETSCOPE_LOG_LEVEL: {os.environ.get('PLANETSCOPE_LOG_LEVEL', 'NOT SET')}")
```

3. **Set variables correctly:**
```bash
# Linux/macOS - add to ~/.bashrc or ~/.zshrc for persistence
export PL_API_KEY="your_key_here"
export PLANETSCOPE_LOG_LEVEL="DEBUG"

# Windows - use setx for persistence
setx PL_API_KEY "your_key_here"
setx PLANETSCOPE_LOG_LEVEL "DEBUG"
```

## Development Issues

### Problem: Tests failing

**Error:**
```
FAILED tests/test_query.py::test_search_scenes - AssertionError
```

**Solutions:**

1. **Run tests with verbose output:**
```bash
python -m pytest tests/ -v --tb=long
```

2. **Check test environment:**
```bash
# Ensure you're in the correct directory
pwd  # Should be in planetscope-py root

# Install test dependencies
pip install -r requirements-dev.txt
```

3. **Run specific test modules:**
```bash
# Test individual components
python -m pytest tests/test_auth.py -v
python -m pytest tests/test_config.py -v
python -m pytest tests/test_query.py -v
python -m pytest tests/test_metadata.py -v
python -m pytest tests/test_rate_limiter.py -v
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

6. **Run tests with specific markers:**
```bash
# Run only fast tests
python -m pytest tests/ -v -m "not slow"

# Run only unit tests (no integration tests)
python -m pytest tests/ -v -m "unit"

# Run with coverage report
python -m pytest tests/ -v --cov=planetscope_py --cov-report=html
```

7. **Debug test failures:**
```bash
# Run single failing test with maximum verbosity
python -m pytest tests/test_query.py::test_search_scenes -vvv --tb=long

# Drop into debugger on failure
python -m pytest tests/test_query.py::test_search_scenes --pdb

# Show local variables in traceback
python -m pytest tests/ -v --tb=long --showlocals
```