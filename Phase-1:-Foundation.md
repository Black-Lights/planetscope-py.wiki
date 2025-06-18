# Phase 1: Foundation

Phase 1 establishes the core infrastructure and foundational components of planetscope-py. This phase is **COMPLETE** with 147/147 tests passing and provides a robust foundation for all subsequent development.

## Overview

The foundation phase implements essential components that every professional Python library needs:

- **Authentication System**: Secure, flexible credential management
- **Configuration Management**: Multi-source configuration with environment support  
- **Input Validation**: Comprehensive geometry, date, and parameter validation
- **Exception Handling**: Professional error hierarchy with detailed context
- **Utility Functions**: Core spatial and temporal operations
- **Security**: API key masking and secure session management

## Core Components

### 1. Authentication System (`auth.py`)

The `PlanetAuth` class provides hierarchical API key detection and secure session management.

#### Key Features
- **Hierarchical Discovery**: Automatic API key detection from multiple sources
- **Secure Validation**: Real-time validation against Planet Data API
- **Session Management**: Cached sessions with retry logic and proper headers
- **Security**: API key masking in logs and error messages

#### Basic Usage
```python
from planetscope_py import PlanetAuth

# Auto-detect API key from environment or config file
auth = PlanetAuth()

# Explicit API key
auth = PlanetAuth(api_key="your_key_here")

# Get authenticated session
session = auth.get_session()
response = session.get("https://api.planet.com/data/v1/")

# Check authentication status
print(f"Authenticated: {auth.is_authenticated}")
print(f"API Key (masked): {auth.api_key}")
```

#### Advanced Features
```python
# Get authentication tuple for external libraries
username, password = auth.get_auth_tuple()

# Refresh session if needed
new_session = auth.refresh_session()

# Custom configuration
from planetscope_py import PlanetScopeConfig
config = PlanetScopeConfig()
auth = PlanetAuth(config=config)
```

### 2. Configuration Management (`config.py`)

The `PlanetScopeConfig` class manages all library settings with support for multiple configuration sources.

#### Configuration Hierarchy
1. **Default Values**: Built-in sensible defaults
2. **System Config**: `~/.planet.json` file
3. **Custom Config**: User-specified configuration files
4. **Environment Variables**: `PLANETSCOPE_*` prefixed overrides

#### Key Settings
```python
from planetscope_py import PlanetScopeConfig

config = PlanetScopeConfig()

# Planet API Configuration
print(f"Base URL: {config.base_url}")  # https://api.planet.com/data/v1
print(f"Rate Limits: {config.rate_limits}")  # {'search': 10, 'activate': 5, ...}
print(f"Timeouts: {config.timeouts}")  # {'connect': 10.0, 'read': 30.0, ...}

# Validation Limits
print(f"Max ROI Area: {config.MAX_ROI_AREA_KM2}")  # 10000 km²
print(f"Max Vertices: {config.MAX_GEOMETRY_VERTICES}")  # 1000
print(f"Default CRS: {config.DEFAULT_CRS}")  # EPSG:4326
```

#### Custom Configuration
```python
# Load custom config file
config = PlanetScopeConfig(config_file="my_config.json")

# Modify settings
config.set('max_retries', 5)
config.set('max_roi_area_km2', 15000)

# Export configuration
config_dict = config.to_dict()
```

### 3. Exception Handling (`exceptions.py`)

Professional exception hierarchy with detailed error context and actionable guidance.

#### Exception Classes
```python
from planetscope_py.exceptions import (
    PlanetScopeError,      # Base exception
    AuthenticationError,   # API key and auth issues
    ValidationError,       # Input validation failures
    RateLimitError,        # API rate limit exceeded
    APIError,              # Planet API communication errors
    ConfigurationError,    # Configuration issues
    AssetError            # Asset activation/download failures
)
```

#### Error Handling Examples
```python
try:
    auth = PlanetAuth()
except AuthenticationError as e:
    print(f"Authentication failed: {e.message}")
    print(f"Available methods: {e.details.get('methods', [])}")
    print(f"Help URL: {e.details.get('help_url', 'N/A')}")

try:
    validate_geometry(invalid_geometry)
except ValidationError as e:
    print(f"Validation error: {e.message}")
    print(f"Details: {e.details}")
```

### 4. Utility Functions (`utils.py`)

Comprehensive utility functions for geometry validation, date handling, and spatial operations.

#### Geometry Validation
```python
from planetscope_py.utils import validate_geometry, validate_roi_size

# Validate GeoJSON geometry
geometry = {
    "type": "Polygon",
    "coordinates": [[[lon1, lat1], [lon2, lat2], [lon3, lat3], [lon4, lat4], [lon1, lat1]]]
}

# Comprehensive validation
valid_geom = validate_geometry(geometry)

# ROI size validation
area_km2 = validate_roi_size(geometry)
print(f"ROI area: {area_km2:.2f} km²")
```

#### Date and Time Validation
```python
from planetscope_py.utils import validate_date_range

# Validate and normalize date ranges
start_iso, end_iso = validate_date_range("2025-01-01", "2025-12-31")
print(f"Date range: {start_iso} to {end_iso}")

# Supports multiple date formats
start_iso, end_iso = validate_date_range(
    "2025-01-01T00:00:00Z", 
    datetime(2025, 12, 31)
)
```

#### Parameter Validation
```python
from planetscope_py.utils import (
    validate_cloud_cover,
    validate_item_types,
    format_api_url
)

# Cloud cover validation (percentage or fraction)
cloud_cover = validate_cloud_cover(15)  # 15% -> 0.15
cloud_cover = validate_cloud_cover(0.2)  # 0.2 -> 0.2

# Item types validation
item_types = validate_item_types(["PSScene", "REOrthoTile"])

# URL formatting
url = format_api_url(
    "https://api.planet.com/data/v1",
    "item-types/PSScene/items",
    limit=100,
    intersects=geometry
)
```

#### Geometry Creation Utilities
```python
from planetscope_py.utils import (
    create_point_geometry,
    create_bbox_geometry,
    calculate_geometry_bounds
)

# Create geometries
point = create_point_geometry(-122.4194, 37.7749)  # San Francisco
bbox = create_bbox_geometry(-122.5, 37.7, -122.3, 37.8)  # SF Bay Area

# Calculate bounds
bounds = calculate_geometry_bounds(polygon_geometry)
min_lon, min_lat, max_lon, max_lat = bounds
```

## Testing Framework

Phase 1 includes a comprehensive testing framework with 100% coverage.

### Test Structure
```
tests/
├── __init__.py
├── conftest.py          # Pytest configuration and fixtures
├── test_auth.py         # Authentication system tests (24 tests)
├── test_config.py       # Configuration management tests (21 tests)
├── test_exceptions.py   # Exception handling tests (48 tests)
└── test_utils.py        # Utility function tests (54 tests)
```

### Running Tests
```bash
# Run all Phase 1 tests
python -m pytest tests/ -v

# Run specific test modules
python -m pytest tests/test_auth.py -v
python -m pytest tests/test_config.py -v
python -m pytest tests/test_exceptions.py -v
python -m pytest tests/test_utils.py -v

# Run with coverage report
python -m pytest tests/ --cov=planetscope_py --cov-report=html

# Expected output: 147/147 tests passing
```

### Test Coverage Report
```bash
# Generate HTML coverage report
python -m pytest tests/ --cov=planetscope_py --cov-report=html

# View report
open htmlcov/index.html  # macOS
start htmlcov/index.html  # Windows
xdg-open htmlcov/index.html  # Linux
```

## Security Features

### API Key Protection
```python
from planetscope_py import PlanetAuth

auth = PlanetAuth(api_key="PLAKabcd1234efgh5678ijkl")

# API key is automatically masked
print(auth.api_key)  # Output: PLAKabcd****ijkl

# Never exposed in:
# - Error messages
# - Log outputs
# - String representations
# - Exception details
```

### Secure Session Management
```python
# Sessions include:
session = auth.get_session()

# Features:
# - HTTPBasicAuth with API key
# - Retry strategy for rate limits
# - Proper User-Agent headers
# - Configurable timeouts
# - Automatic error handling
```

### Configuration File Security
```python
# Configuration files are validated
from planetscope_py import PlanetScopeConfig
from planetscope_py.exceptions import ConfigurationError

try:
    config = PlanetScopeConfig(config_file="config.json")
except ConfigurationError as e:
    print(f"Config error: {e.message}")
    print(f"File: {e.details.get('file')}")
    print(f"Error: {e.details.get('error')}")
```

## Performance Optimizations

### Lazy Loading
```python
# Configuration and sessions are created on-demand
auth = PlanetAuth()  # No API calls made yet
session = auth.get_session()  # Session created and validated here
```

### Caching
```python
# Sessions are cached and reused
session1 = auth.get_session()
session2 = auth.get_session()  # Returns cached session

# Refresh when needed
new_session = auth.refresh_session()
```

### Resource Management
```python
# Efficient geometry operations using Shapely
# Optimized coordinate transformations with PyProj
# High-performance JSON processing with orjson
```

## Cross-Platform Compatibility

### Operating System Support
- **Windows**: Full compatibility with proper path handling
- **macOS**: Native support with proper home directory detection
- **Linux**: Complete support with standard conventions

### Python Version Support
- **Python 3.10+**: Full support with modern syntax
- **Type Hints**: Progressive type annotation implementation
- **Dependency Management**: Compatible with latest package versions

### Environment Detection
```python
# Automatic home directory detection
from pathlib import Path
import os

try:
    config_path = Path.home() / ".planet.json"
except (RuntimeError, OSError):
    # Fallback for cases where home directory detection fails
    home_dir = os.environ.get(
        "USERPROFILE", os.environ.get("HOME", os.getcwd())
    )
    config_path = Path(home_dir) / ".planet.json"
```

## Code Quality Standards

### Code Formatting
```bash
# Black formatter for consistent code style
black planetscope_py/ tests/

# Flake8 for linting
flake8 planetscope_py/ tests/

# MyPy for type checking
mypy planetscope_py/
```

### Documentation Standards
```python
def validate_geometry(geometry: Dict[str, Any]) -> Dict[str, Any]:
    """Validate GeoJSON geometry object.

    Args:
        geometry: GeoJSON geometry dictionary

    Returns:
        Validated and normalized geometry

    Raises:
        ValidationError: If geometry is invalid

    Example:
        valid_geom = validate_geometry({
            "type": "Polygon",
            "coordinates": [[[lon1, lat1], [lon2, lat2], ...]]
        })
    """
```

## Common Usage Patterns

### Basic Authentication Setup
```python
from planetscope_py import PlanetAuth

# Method 1: Environment variable (recommended)
# Set PL_API_KEY environment variable
auth = PlanetAuth()

# Method 2: Configuration file
# Create ~/.planet.json with api_key
auth = PlanetAuth()

# Method 3: Direct parameter
auth = PlanetAuth(api_key="your_key_here")
```

### Configuration Management
```python
from planetscope_py import PlanetScopeConfig

# Load default configuration
config = PlanetScopeConfig()

# Access settings
print(f"API Base URL: {config.base_url}")
print(f"Rate Limits: {config.rate_limits}")
print(f"Timeouts: {config.timeouts}")

# Modify settings
config.set('max_retries', 5)
config.set('max_roi_area_km2', 15000)
```

### Error Handling
```python
from planetscope_py.exceptions import ValidationError
from planetscope_py.utils import validate_geometry, validate_roi_size

try:
    # Validate user input
    valid_geom = validate_geometry(user_geometry)
    area = validate_roi_size(valid_geom)
    
except ValidationError as e:
    # Handle validation errors with context
    print(f"Validation failed: {e.message}")
    print(f"Error details: {e.details}")
    
    # Provide user feedback
    if "area too large" in e.message:
        max_area = e.details.get('max_allowed', 10000)
        print(f"Please reduce ROI size below {max_area} km²")
```

## Validation Examples

### Geometry Validation
```python
from planetscope_py.utils import validate_geometry

# Valid polygon
valid_polygon = {
    "type": "Polygon",
    "coordinates": [[
        [-122.5, 37.7],
        [-122.3, 37.7],
        [-122.3, 37.8],
        [-122.5, 37.8],
        [-122.5, 37.7]  # Closed polygon
    ]]
}

try:
    validated = validate_geometry(valid_polygon)
    print(" Geometry is valid")
except ValidationError as e:
    print(f" Invalid geometry: {e.message}")
```

### Date Range Validation
```python
from planetscope_py.utils import validate_date_range
from datetime import datetime

# String dates
start, end = validate_date_range("2025-01-01", "2025-12-31")

# Mixed formats
start, end = validate_date_range(
    "2025-01-01T00:00:00Z",
    datetime(2025, 12, 31)
)

# ISO format output for Planet API
print(f"Start: {start}")  # 2025-01-01T00:00:00.000000Z
print(f"End: {end}")      # 2025-12-31T00:00:00.000000Z
```

## Phase 1 Verification

Run this verification script to confirm Phase 1 is working correctly:

```python
#!/usr/bin/env python3
"""Phase 1 verification script"""

def verify_phase1():
    print(" Verifying Phase 1 components...")
    
    try:
        # Test imports
        from planetscope_py import PlanetAuth, PlanetScopeConfig
        from planetscope_py.utils import validate_geometry, validate_date_range
        from planetscope_py.exceptions import ValidationError
        print(" All imports successful")
        
        # Test configuration
        config = PlanetScopeConfig()
        assert config.base_url == "https://api.planet.com/data/v1"
        print(" Configuration system working")
        
        # Test utilities
        start, end = validate_date_range("2025-01-01", "2025-12-31")
        assert start.endswith("Z")
        print(" Utility functions working")
        
        # Test exception handling
        try:
            validate_geometry({"type": "Invalid"})
        except ValidationError:
            print(" Exception handling working")
        
        print("\n Phase 1 verification complete!")
        return True
        
    except Exception as e:
        print(f" Phase 1 verification failed: {e}")
        return False

if __name__ == "__main__":
    success = verify_phase1()
    exit(0 if success else 1)
```

## Next Steps

With Phase 1 complete, you now have:

 **Robust Authentication** - Secure, flexible credential management  
 **Configuration System** - Multi-source, environment-aware settings  
 **Input Validation** - Comprehensive geometry and parameter validation  
 **Exception Handling** - Professional error hierarchy with context  
 **Utility Functions** - Core spatial and temporal operations  
 **Security Features** - API key protection and secure sessions  
 **Testing Framework** - 100% test coverage with comprehensive suites  

**Ready for Phase 2**: [[Planet API Integration](https://claude.ai/chat/f2d0a1d7-f9da-44f6-be74-bdaf705b9d30)](Phase-2:-Planet-API-Integration)

## Summary

Phase 1 provides a rock-solid foundation for planetscope-py with:

- **24 authentication tests** ensuring secure API access
- **21 configuration tests** validating multi-source settings
- **48 exception tests** covering all error scenarios
- **54 utility tests** verifying spatial and temporal operations

This foundation enables Phase 2 development to focus on Planet API integration while maintaining the highest standards of code quality, security, and reliability.