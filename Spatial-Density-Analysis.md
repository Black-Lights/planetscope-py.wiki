# Spatial Density Analysis

The spatial density analysis engine is a core component of PlanetScope-py that calculates scene coverage density across user-defined grids. This powerful system provides multiple computational methods optimized for different use cases, from quick analysis to large-scale research applications.

## Overview

Spatial density analysis answers the fundamental question: **"How many satellite scenes cover each area of my region of interest?"** This information is crucial for:

- **Acquisition Planning**: Identify areas with insufficient coverage
- **Data Quality Assessment**: Understand coverage density patterns
- **Research Applications**: Analyze temporal and spatial coverage trends
- **Operational Monitoring**: Plan data collection strategies

## Quick Start

```python
from planetscope_py import SpatialDensityEngine, DensityConfig, DensityMethod, PlanetScopeQuery
from shapely.geometry import box

# Search for scenes
query = PlanetScopeQuery()
results = query.search_scenes(
    geometry=box(9.04, 45.40, 9.28, 45.52),  # Milan area
    start_date="2024-06-01",
    end_date="2024-06-20"
)

# Configure spatial analysis
config = DensityConfig(
    resolution=30.0,  # 30m grid cells
    method=DensityMethod.RASTERIZATION  # Rasterization method selection
)

# Calculate density
engine = SpatialDensityEngine(config)
result = engine.calculate_density(
    scene_footprints=results['features'],
    roi_geometry=box(9.04, 45.40, 9.28, 45.52)
)

print(f"Analysis completed: {result.method_used.value}")
print(f"Grid: {result.grid_info['width']}×{result.grid_info['height']} cells")
print(f"Density range: {result.stats['min']}-{result.stats['max']} scenes per cell")
```

## Key Concepts

### Grid Resolution
The **resolution** parameter defines the size of each grid cell in meters:
- **3m**: Ultra-high resolution for detailed analysis (sub-pixel level)
- **10m**: High resolution matching PlanetScope native resolution
- **30m**: Standard resolution for most applications
- **100m**: Fast analysis for large areas
- **1000m**: Regional-scale analysis

### Computational Methods

PlanetScope-py provides three computational methods, each optimized for different scenarios:

#### 1. Rasterization Method
**Best for**: Most use cases, high-resolution analysis
- **Speed**: Fastest (0.01-0.1 seconds for typical datasets)
- **Memory**: Efficient for high-resolution grids
- **Accuracy**: High for regular grids
- **Use when**: Default choice for most applications

#### 2. Vector Overlay Method  
**Best for**: Maximum precision, irregular geometries
- **Speed**: Moderate (10-60 seconds for typical datasets)
- **Memory**: Higher memory usage
- **Accuracy**: Highest geometric precision
- **Use when**: Complex geometries, precision-critical analysis

#### 3. Adaptive Grid Method
**Best for**: Very large areas, memory-constrained systems
- **Speed**: Variable (optimized for dataset characteristics)
- **Memory**: Most efficient for large areas
- **Accuracy**: Good with intelligent refinement
- **Use when**: Large ROIs (>1000 km²), limited memory

## Configuration Options

### DensityConfig Parameters

```python
from planetscope_py.density_engine import DensityConfig, DensityMethod

config = DensityConfig(
    resolution=30.0,                    # Grid cell size in meters
    method=DensityMethod.AUTO,          # Computational method
    max_memory_gb=8.0,                  # Memory limit for calculations
    parallel_workers=4,                 # Number of CPU cores to use
    chunk_size_km=50.0,                 # Processing chunk size for large ROIs
    no_data_value=-9999.0               # Value for areas outside ROI
)
```

### Method Selection

```python
# Automatic selection (recommended)
config = DensityConfig(method=DensityMethod.AUTO)

# Force specific method
config = DensityConfig(method=DensityMethod.RASTERIZATION)
config = DensityConfig(method=DensityMethod.VECTOR_OVERLAY)
config = DensityConfig(method=DensityMethod.ADAPTIVE_GRID)
```

## Understanding Results

### DensityResult Object

The analysis returns a `DensityResult` object containing:

```python
result = engine.calculate_density(...)

# Core results
result.density_array      # 2D numpy array with density values
result.transform         # Geospatial transform for coordinates
result.crs              # Coordinate reference system
result.bounds           # Bounding box (minx, miny, maxx, maxy)

# Statistics
result.stats['min']      # Minimum density value
result.stats['max']      # Maximum density value  
result.stats['mean']     # Mean density across grid
result.stats['std']      # Standard deviation
result.stats['median']   # Median density
result.stats['count']    # Number of valid cells

# Metadata
result.computation_time  # Analysis duration in seconds
result.method_used      # Actual method used
result.grid_info        # Grid dimensions and properties
```

### Interpreting Density Values

Density values represent the **number of scenes covering each grid cell**:

- **0**: No scene coverage
- **1-5**: Low coverage
- **6-15**: Moderate coverage  
- **16+**: High coverage

Example interpretation:
```python
if result.stats['mean'] < 5:
    print("Low overall coverage - consider expanding search criteria")
elif result.stats['mean'] > 15:
    print("High coverage - good for temporal analysis")
else:
    print("Moderate coverage - suitable for most applications")
```

## Performance Optimization

### Automatic Method Selection

The `DensityMethod.AUTO` option automatically selects the optimal method based on:

1. **Dataset size**: Number of scenes and ROI area
2. **Grid resolution**: Target cell size
3. **Memory constraints**: Available system memory
4. **Performance requirements**: Speed vs precision trade-offs

### Performance Guidelines

| Use Case | Recommended Method | Expected Time |
|----------|-------------------|---------------|
| Quick analysis (<100 scenes) | Rasterization | <1 second |
| Standard workflow (100-1000 scenes) | Auto selection | 1-30 seconds |
| High precision analysis | Vector Overlay | 30-300 seconds |
| Large areas (>1000 km²) | Adaptive Grid | Variable |
| High resolution (3-10m) | Rasterization | 1-10 seconds |

### Memory Considerations

```python
# For high-resolution analysis
config = DensityConfig(
    resolution=3.0,
    max_memory_gb=16.0,  # Increase memory limit
    parallel_workers=6    # Use more CPU cores
)

# For memory-constrained systems
config = DensityConfig(
    resolution=100.0,     # Use coarser resolution
    max_memory_gb=4.0,    # Lower memory limit
    chunk_size_km=25.0    # Smaller processing chunks
)
```

## Common Use Cases

### 1. Coverage Assessment
```python
# Assess coverage for acquisition planning
config = DensityConfig(resolution=100.0, method=DensityMethod.RASTERIZATION)
result = engine.calculate_density(scenes, roi)

# Identify low-coverage areas
low_coverage_threshold = 3
low_coverage_percentage = (
    np.sum(result.density_array < low_coverage_threshold) / 
    result.density_array.size * 100
)
print(f"{low_coverage_percentage:.1f}% of area has low coverage")
```

### 2. High-Resolution Analysis
```python
# Detailed analysis at PlanetScope native resolution
config = DensityConfig(
    resolution=10.0,  # Match PlanetScope pixel size
    method=DensityMethod.RASTERIZATION,
    max_memory_gb=8.0
)
result = engine.calculate_density(scenes, roi)
```

### 3. Large-Scale Analysis
```python
# Country or continent-scale analysis
config = DensityConfig(
    resolution=1000.0,  # 1km cells for regional analysis
    method=DensityMethod.ADAPTIVE_GRID,
    max_memory_gb=16.0,
    chunk_size_km=100.0
)
result = engine.calculate_density(scenes, large_roi)
```

### 4. Sub-Pixel Analysis
```python
# Analysis finer than scene resolution
config = DensityConfig(
    resolution=3.0,  # 3m cells (finer than 10m scenes)
    method=DensityMethod.RASTERIZATION,
    max_memory_gb=16.0
)
result = engine.calculate_density(scenes, roi)
print("Sub-pixel density analysis reveals scene overlap patterns")
```

## Error Handling

Common issues and solutions:

### Memory Errors
```python
try:
    result = engine.calculate_density(scenes, roi)
except MemoryError:
    # Reduce resolution or ROI size
    config = DensityConfig(resolution=100.0, max_memory_gb=16.0)
    engine = SpatialDensityEngine(config)
    result = engine.calculate_density(scenes, roi)
```

### Performance Issues
```python
import time

start_time = time.time()
result = engine.calculate_density(scenes, roi)
elapsed_time = time.time() - start_time

if elapsed_time > 60:  # If analysis takes more than 1 minute
    print("Consider using rasterization method for faster analysis")
    config = DensityConfig(method=DensityMethod.RASTERIZATION)
```

### Validation Errors
```python
from planetscope_py.exceptions import ValidationError

try:
    result = engine.calculate_density(scenes, roi)
except ValidationError as e:
    print(f"Input validation failed: {e}")
    # Check geometry validity, date ranges, etc.
```

## Next Steps

- **[Visualization & Export](Visualization-&-Export)**: Learn how to create maps and export results
- **[Computational Methods](Computational-Methods)**: Detailed comparison of algorithms
- **[High Resolution Analysis](High-Resolution-Analysis)**: Advanced techniques for 3m analysis
- **[Performance Optimization](Performance-Optimization)**: Tuning for specific use cases
- **[Spatial Analysis Examples](Spatial-Analysis-Examples)**: Complete workflow examples