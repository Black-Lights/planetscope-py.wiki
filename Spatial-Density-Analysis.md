# Spatial Density Analysis

The enhanced spatial density analysis engine is a core component of PlanetScope-py that calculates scene coverage density with coordinate system fixes, increased scene footprint limits, and one-line functions for rapid analysis.

## Enhanced Features

- **Fixed coordinate system display** - No more mirrored/flipped maps  
- **Increased scene footprint limits** - 150+ default (up to 1000+)  
- **One-line functions** - Individual plot access with single commands  
- **Enhanced ROI clipping** - Proper polygon-shaped outputs  
- **Dynamic histogram bins** - No more fixed 11-19 ranges  
- **Robust GeoTIFF export** - With coordinate fixes and PROJ error handling

## Overview

Spatial density analysis answers the fundamental question: **"How many satellite scenes cover each area of my region of interest?"** This information is crucial for:

- **Acquisition Planning**: Identify areas with insufficient coverage
- **Data Quality Assessment**: Understand coverage density patterns
- **Research Applications**: Analyze temporal and spatial coverage trends
- **Operational Monitoring**: Plan data collection strategies

## Quick Start

### Ultra-Simple Analysis (1-line)

```python
from planetscope_py import quick_planet_analysis
from shapely.geometry import box

# Milan area ROI
milan_roi = box(9.04, 45.40, 9.28, 45.52)

# Complete analysis in 1 line
result = quick_planet_analysis(milan_roi, "last_month")

print(f"Found {result['scenes_found']} scenes")
print(f"Mean density: {result['summary']['mean_density']:.1f}")
```

### Standard Workflow

```python
from planetscope_py import SpatialDensityEngine, DensityConfig, DensityMethod, PlanetScopeQuery

# Search for scenes
query = PlanetScopeQuery()
scenes = query.search_scenes(
    geometry=milan_roi,
    start_date="2024-06-01",
    end_date="2024-06-20"
)

# Configure analysis
config = DensityConfig(
    resolution=30.0,
    method=DensityMethod.RASTERIZATION
)

# Calculate density
engine = SpatialDensityEngine(config)
result = engine.calculate_density(
    scene_footprints=scenes['features'],
    roi_geometry=milan_roi
)

print(f"Grid: {result.grid_info['width']}×{result.grid_info['height']} cells")
```

## One-Line Functions

### Individual Plot Functions

```python
from planetscope_py import plot_density_map_only, plot_footprints_only, export_geotiff_only

# Just get density map (fixed coordinate system)
fig = plot_density_map_only(milan_roi, "last_month", "density.png")

# Just get footprints (300+ scenes default)
fig = plot_footprints_only(milan_roi, "last_month", max_scenes=500)

# Just export GeoTIFF + QML files
success = export_geotiff_only(milan_roi, "last_month", "output.tif")
```

### Access from Results

```python
# Use results from complete analysis
from planetscope_py.visualization import plot_density_only

result = quick_planet_analysis(milan_roi, "last_month")

# Individual plots from results
plot_density_only(result['density_result'], milan_roi, "density.png")
```

## Key Concepts

### Grid Resolution
The **resolution** parameter defines the size of each grid cell in meters:
- **3m**: High resolution matching PlanetScope native resolution
- **30m**: Standard resolution for most applications
- **100m**: Fast analysis for large areas
- **1000m**: Regional-scale analysis

### Computational Methods

#### 1. Rasterization Method
**Best for**: Most use cases, high-resolution analysis
- **Speed**: Fastest (0.01-0.1 seconds)
- **Memory**: Efficient for high-resolution grids
- **Accuracy**: High for regular grids

#### 2. Vector Overlay Method  
**Best for**: Maximum precision, irregular geometries
- **Speed**: Moderate (10-60 seconds)
- **Memory**: Higher memory usage
- **Accuracy**: Highest geometric precision

#### 3. Adaptive Grid Method
**Best for**: Very large areas, memory-constrained systems
- **Speed**: Variable (optimized for dataset)
- **Memory**: Most efficient for large areas
- **Accuracy**: Good with intelligent refinement

## Configuration

### Enhanced Configuration

```python
from planetscope_py import DensityConfig, DensityMethod

# Standard configuration
config = DensityConfig(
    resolution=30.0,
    method=DensityMethod.RASTERIZATION,
    max_scenes_footprint=300  # Enhanced: increased from 50
)

# Advanced configuration
config = DensityConfig(
    resolution=30.0,
    method=DensityMethod.AUTO,
    max_memory_gb=8.0,
    parallel_workers=4,
    chunk_size_km=50.0,
    coordinate_system_fixes=True,  # Enhanced: fixed coordinate display
    clip_to_roi=True  # Enhanced: proper polygon clipping
)
```

### Method Selection

```python
# Automatic selection (recommended)
config = DensityConfig(method=DensityMethod.AUTO)

# Force specific method
config = DensityConfig(method=DensityMethod.RASTERIZATION)
```

## Understanding Results

### Enhanced DensityResult Object

```python
result = engine.calculate_density(...)

# Core results (coordinate-corrected)
result.density_array      # 2D numpy array with fixed orientation
result.transform         # Corrected geospatial transform
result.crs              # Coordinate reference system
result.bounds           # Bounding box (minx, miny, maxx, maxy)

# Enhanced statistics
result.stats['min']      # Minimum density value
result.stats['max']      # Maximum density value  
result.stats['mean']     # Mean density across grid
result.stats['median']   # Median density (enhanced)
result.stats['count']    # Number of valid cells

# Enhanced metadata
result.computation_time  # Analysis duration
result.method_used      # Actual method used
result.coordinate_fixes_applied  # Enhanced: coordinate system fixes
```

### Interpreting Density Values

Density values represent the **number of scenes covering each grid cell**:

- **0**: No scene coverage
- **1-5**: Low coverage
- **6-15**: Moderate coverage  
- **16+**: High coverage

## Performance Guidelines

| Use Case | Recommended Method | Enhanced Features |
|----------|-------------------|-------------------|
| Quick analysis | `quick_planet_analysis()` | One-line execution |
| Standard workflow | Rasterization | Fixed coordinates |
| High precision | Vector Overlay | Enhanced clipping |
| Large areas | Adaptive Grid | Memory optimization |
| High resolution (3-10m) | Rasterization | Coordinate fixes |

## Advanced Use Cases

### 1. Coverage Assessment with Enhanced Analytics

```python
# Comprehensive coverage assessment
result = quick_planet_analysis(roi, "last_month", resolution=50.0)

# Enhanced coverage metrics
coverage_stats = {
    'total_area_km2': result['summary']['roi_area_km2'],
    'scenes_found': result['scenes_found'],
    'mean_density': result['summary']['mean_density'],
    'max_density': result['summary']['max_density'],
    'coverage_completeness': min(result['summary']['mean_density'] / 10.0, 1.0),
    'data_gaps': result['summary']['mean_density'] < 3.0
}

print(f"Coverage Assessment:")
print(f"  Area: {coverage_stats['total_area_km2']:.0f} km²")
print(f"  Scenes: {coverage_stats['scenes_found']}")
print(f"  Average density: {coverage_stats['mean_density']:.1f} scenes/pixel")
print(f"  Coverage completeness: {coverage_stats['coverage_completeness']*100:.0f}%")

if coverage_stats['data_gaps']:
    print("⚠️  Low coverage detected - consider expanding search criteria")
```

### 2. High-Resolution Analysis with Coordinate Fixes

```python
# Ultra-high resolution analysis (3m native resolution)
result = quick_planet_analysis(
    small_roi, "last_month",
    resolution=3.0,                           # Native PlanetScope resolution
    max_scenes_footprint=500,                 # Enhanced: show more scenes
    coordinate_system_fixes=True,             # Essential for accuracy
    clip_to_roi=True                          # Precise polygon clipping
)

# Validate coordinate fixes applied
if result['summary'].get('coordinate_system_corrected', False):
    print("✓ Enhanced coordinate system fixes applied")
    print(f"✓ Resolution: {result['summary']['analysis_resolution_m']}m")
    print(f"✓ Grid size: {result['density_result'].grid_info['width']}×{result['density_result'].grid_info['height']}")
```

### 3. Large-Scale Analysis with Memory Optimization

```python
# Regional analysis (country/state level)
large_roi = box(-125, 32, -114, 42)  # California-sized area

result = quick_planet_analysis(
    large_roi, "last_3_months",
    resolution=1000.0,                        # 1km cells for regional scale
    method=DensityMethod.ADAPTIVE_GRID,       # Memory-efficient method
    max_memory_gb=32.0,                       # Increased memory limit
    chunk_size_km=100.0,                      # Large chunks for efficiency
    max_scenes_footprint=1000                 # Enhanced: show many scenes
)

print(f"Large-scale analysis completed:")
print(f"  Method: {result['density_result'].method_used.value}")
print(f"  Computation time: {result['summary']['computation_time_s']:.1f}s")
print(f"  Scenes displayed: {result['summary']['max_scenes_displayed']}")
```

### 4. Comparative Analysis Across Methods

```python
# Compare methods with enhanced features
methods = ['rasterization', 'vector_overlay', 'adaptive_grid']
comparison_results = {}

for method in methods:
    print(f"Running {method} analysis...")
    result = quick_planet_analysis(
        roi, "last_month", 
        method=method,
        max_scenes_footprint=200,             # Enhanced limits
        create_visualizations=False,          # Skip plots for comparison
        export_geotiff=False
    )
    
    comparison_results[method] = {
        'computation_time': result['summary']['computation_time_s'],
        'mean_density': result['summary']['mean_density'],
        'method_used': result['density_result'].method_used.value,
        'coordinate_fixes': result['summary'].get('coordinate_system_corrected', False)
    }

# Display comparison
print("\nMethod Comparison:")
for method, stats in comparison_results.items():
    print(f"{method:15} | {stats['computation_time']:6.2f}s | {stats['mean_density']:6.1f} avg | Fixes: {stats['coordinate_fixes']}")
```

### 5. Temporal Analysis with Enhanced Features

```python
# Multi-period analysis with enhanced visualization
time_periods = [
    "2024-01-01/2024-01-31",  # January
    "2024-04-01/2024-04-30",  # April  
    "2024-07-01/2024-07-31",  # July
    "2024-10-01/2024-10-31"   # October
]

temporal_results = {}
for i, period in enumerate(time_periods):
    print(f"Analyzing period {i+1}/4: {period}")
    
    result = quick_planet_analysis(
        roi, period,
        resolution=50.0,
        max_scenes_footprint=300,             # Enhanced: more scenes
        output_dir=f"./temporal_analysis/period_{i+1}",
        coordinate_system_fixes=True          # Consistent coordinates
    )
    
    temporal_results[period] = result['summary']['mean_density']

# Seasonal analysis
seasonal_avg = sum(temporal_results.values()) / len(temporal_results)
print(f"\nTemporal Analysis Summary:")
print(f"Seasonal average density: {seasonal_avg:.1f} scenes/pixel")

for period, density in temporal_results.items():
    month = period.split('-')[1]
    deviation = ((density - seasonal_avg) / seasonal_avg) * 100
    print(f"  {month}: {density:.1f} ({deviation:+.0f}% from average)")
```

### 6. Quality Control and Validation

```python
# Enhanced quality control workflow
def validate_analysis_quality(result, roi_polygon):
    """Enhanced quality validation with coordinate system checks."""
    
    validation_report = {
        'coordinate_system_validated': False,
        'scene_limits_adequate': False,
        'roi_clipping_accurate': False,
        'density_range_reasonable': False,
        'performance_acceptable': False
    }
    
    # Check coordinate system fixes
    if result['summary'].get('coordinate_system_corrected', False):
        validation_report['coordinate_system_validated'] = True
        print("✓ Coordinate system fixes validated")
    
    # Check enhanced scene limits
    scenes_displayed = result['summary'].get('max_scenes_displayed', 0)
    if scenes_displayed >= 150:  # Enhanced minimum
        validation_report['scene_limits_adequate'] = True
        print(f"✓ Enhanced scene limits: {scenes_displayed} scenes displayed")
    
    # Check ROI clipping accuracy
    if result['summary'].get('roi_area_km2', 0) > 0:
        validation_report['roi_clipping_accurate'] = True
        print("✓ ROI clipping applied correctly")
    
    # Check density values are reasonable
    mean_density = result['summary']['mean_density']
    if 0 <= mean_density <= 50:  # Reasonable range
        validation_report['density_range_reasonable'] = True
        print(f"✓ Density range reasonable: {mean_density:.1f} scenes/pixel")
    
    # Check performance
    computation_time = result['summary']['computation_time_s']
    if computation_time < 300:  # Under 5 minutes
        validation_report['performance_acceptable'] = True
        print(f"✓ Performance acceptable: {computation_time:.1f}s")
    
    # Overall validation
    all_passed = all(validation_report.values())
    print(f"\nOverall validation: {'✓ PASSED' if all_passed else '⚠️ ISSUES DETECTED'}")
    
    return validation_report

# Run validation
validation = validate_analysis_quality(result, roi)
```

## Enhanced Visualization

### Summary Plot with Fixes

```python
from planetscope_py.visualization import DensityVisualizer

result = quick_planet_analysis(milan_roi, "last_month")

# Enhanced 4-panel summary with coordinate fixes
visualizer = DensityVisualizer()
fig = visualizer.create_summary_plot(
    density_result=result['density_result'],
    roi_polygon=milan_roi,
    max_scenes_footprint=300  # Enhanced: increased limits
)
```

### One-Line Exports

```python
# Enhanced GeoTIFF with coordinate fixes
success = export_geotiff_only(milan_roi, "last_month", "density.tif")
# Automatically creates: density.tif + density.qml (QGIS style)

# Individual plots with fixes
plot_density_map_only(milan_roi, "last_month", "density.png")
plot_footprints_only(milan_roi, "last_month", "footprints.png", max_scenes=500)
```

## Troubleshooting Guide

### Common Issues and Enhanced Solutions

#### Issue: Coordinate System Display Problems
```python
# Problem: Maps appear flipped or mirrored
# Solution: Enhanced coordinate fixes are automatic in v4.0+

result = quick_planet_analysis(roi, "last_month")
if result['summary'].get('coordinate_system_corrected', False):
    print("✓ Coordinate system fixes automatically applied")
else:
    # Manual fix if needed
    result = quick_planet_analysis(roi, "last_month", coordinate_system_fixes=True)
```

#### Issue: Too Many Scenes to Display
```python
# Problem: Scene footprint plots show only 50 scenes
# Solution: Enhanced scene limits (up to 1000+)

from planetscope_py import plot_footprints_only

# Enhanced: Default is now 300, can go up to 1000+
fig = plot_footprints_only(roi, "last_month", max_scenes=1000)

# Or configure in main analysis
result = quick_planet_analysis(roi, "last_month", max_scenes_footprint=500)
```

#### Issue: Memory Errors with Large Areas
```python
# Problem: MemoryError with large ROIs or high resolution
# Solution: Enhanced memory management

try:
    result = quick_planet_analysis(large_roi, "last_month", resolution=10.0)
except MemoryError:
    # Enhanced fallback strategy
    result = quick_planet_analysis(
        large_roi, "last_month",
        resolution=100.0,                     # Coarser resolution
        method=DensityMethod.ADAPTIVE_GRID,   # Memory-efficient method
        chunk_size_km=50.0,                   # Smaller chunks
        max_memory_gb=8.0                     # Conservative limit
    )
```

#### Issue: PROJ Database Errors
```python
# Problem: CRS/projection errors during export
# Solution: Enhanced PROJ error handling (automatic)

from planetscope_py import export_geotiff_only

# Enhanced: Automatic fallback CRS options
success = export_geotiff_only(roi, "last_month", "output.tif")
if success:
    print("✓ GeoTIFF exported with enhanced error handling")
    # Also creates output.qml automatically
```

#### Issue: Histogram Shows Fixed Ranges (11-19)
```python
# Problem: Histogram bins stuck at 11-19 range
# Solution: Enhanced dynamic bin calculation (automatic)

from planetscope_py import plot_histogram_only

# Enhanced: Automatic dynamic bins based on data range
fig = plot_histogram_only(roi, "last_month", "histogram.png")
# No more fixed 11-19 ranges - bins adapt to actual data
```

#### Issue: Slow Performance
```python
# Problem: Analysis takes too long
# Solution: Enhanced method selection and optimization

# Check dataset characteristics first
roi_area = calculate_area_km2(roi)
estimated_scenes = roi_area * 0.1  # Rough estimate

if roi_area > 1000:  # Large area
    method = DensityMethod.ADAPTIVE_GRID
    resolution = 100.0
elif estimated_scenes > 500:  # Many scenes
    method = DensityMethod.RASTERIZATION
    resolution = 30.0
else:
    method = DensityMethod.AUTO
    resolution = 30.0

result = quick_planet_analysis(
    roi, "last_month",
    method=method,
    resolution=resolution,
    parallel_workers=6                        # Enhanced: use more cores
)
```

### Performance Monitoring

```python
import time

# Enhanced performance monitoring
start_time = time.time()
result = quick_planet_analysis(roi, "last_month")
total_time = time.time() - start_time

print(f"Performance Report:")
print(f"  Total time: {total_time:.1f}s")
print(f"  Computation time: {result['summary']['computation_time_s']:.1f}s")
print(f"  Overhead: {total_time - result['summary']['computation_time_s']:.1f}s")
print(f"  Method used: {result['density_result'].method_used.value}")
print(f"  Grid size: {result['density_result'].grid_info['width']}×{result['density_result'].grid_info['height']}")

# Performance recommendations
if total_time > 120:  # More than 2 minutes
    print("\n⚡ Performance Tips:")
    print("  - Try resolution=100.0 for faster analysis")
    print("  - Use method='rasterization' for speed")
    print("  - Reduce max_scenes_footprint for faster visualization")
```

### Debug Mode

```python
# Enhanced debug information
import logging
logging.getLogger('planetscope_py').setLevel(logging.DEBUG)

# Run analysis with detailed logging
result = quick_planet_analysis(
    roi, "last_month",
    resolution=30.0,
    max_scenes_footprint=200
)

# Check debug information
print(f"Debug Info:")
print(f"  Coordinate fixes applied: {result['summary'].get('coordinate_system_corrected', False)}")
print(f"  ROI clipping: {result['summary'].get('roi_clipped', False)}")
print(f"  Enhanced features: {result['summary'].get('enhanced_version', False)}")
```

### Common Issues and Solutions

```python
# Memory management with enhanced configuration
try:
    result = quick_planet_analysis(large_roi, "last_month", resolution=30.0)
except MemoryError:
    # Fallback with optimized settings
    result = quick_planet_analysis(
        large_roi, "last_month", 
        resolution=100.0,           # Coarser resolution
        max_memory_gb=8.0,         # Lower memory limit
        chunk_size_km=50.0         # Smaller chunks
    )

# Enhanced coordinate system validation
from planetscope_py.exceptions import ValidationError

try:
    result = quick_planet_analysis(roi, "last_month")
except ValidationError as e:
    print(f"Validation failed: {e}")
    # Enhanced error messages include coordinate system context

# Performance optimization with method selection
if roi_area_km2 > 1000:  # Large area
    method = DensityMethod.ADAPTIVE_GRID
elif scene_count > 500:  # Many scenes
    method = DensityMethod.RASTERIZATION  
else:
    method = DensityMethod.AUTO

result = quick_planet_analysis(roi, "last_month", method=method)
```

### Enhanced Error Recovery

| Error Type | Enhanced Solution | Configuration |
|------------|-------------------|---------------|
| MemoryError | Automatic chunking + reduced resolution | `chunk_size_km=50.0, resolution=100.0` |
| PROJ errors | Multiple CRS fallbacks | `coordinate_system_fixes=True` |
| Large datasets | Adaptive grid method | `method=DensityMethod.ADAPTIVE_GRID` |
| Coordinate issues | Built-in fixes | `coordinate_system_fixes=True` |
| Geometry errors | Automatic validation | `validate_geometries=True` |

## Performance Optimization

### Enhanced Performance Guidelines

| Use Case | Enhanced Method | Configuration | Expected Time |
|----------|-----------------|---------------|---------------|
| Quick analysis | `quick_planet_analysis()` | Default settings | <30 seconds |
| Standard workflow | Rasterization + fixes | `method="rasterization"` | 1-60 seconds |
| High precision | Vector overlay | `method="vector_overlay"` | 1-5 minutes |
| Large areas (>1000 km²) | Adaptive grid | `method="adaptive_grid"` | 2-10 minutes |
| High resolution (3-10m) | Rasterization + fixes | `resolution=3.0, coordinate_system_fixes=True` | 1-30 seconds |
| Memory constrained | Chunked processing | `chunk_size_km=25.0, max_memory_gb=4.0` | Variable |

### Memory Optimization

```python
# Memory-efficient configuration for large areas
large_area_config = {
    'resolution': 100.0,                      # Coarser resolution
    'method': DensityMethod.ADAPTIVE_GRID,    # Memory-efficient method
    'chunk_size_km': 50.0,                    # Smaller chunks
    'max_memory_gb': 8.0,                     # Conservative limit
    'parallel_workers': 2                     # Fewer workers
}

# High-resolution configuration for detailed analysis
high_res_config = {
    'resolution': 3.0,                        # Native PlanetScope resolution
    'method': DensityMethod.RASTERIZATION,    # Fastest method
    'chunk_size_km': 25.0,                    # Smaller chunks for memory
    'max_memory_gb': 16.0,                    # Higher limit
    'coordinate_system_fixes': True           # Essential for accuracy
}

# Balanced configuration for most use cases
balanced_config = {
    'resolution': 30.0,                       # Standard resolution
    'method': DensityMethod.AUTO,             # Automatic selection
    'chunk_size_km': 200.0,                   # Optimal chunk size
    'max_memory_gb': 16.0,                    # Standard limit
    'coordinate_system_fixes': True,          # Enhanced accuracy
    'validate_geometries': True               # Input validation
}
```

## Configuration Reference

### DensityConfig Parameters

```python
from planetscope_py import DensityConfig, DensityMethod

config = DensityConfig(
    resolution=30.0,                          # Grid cell size in meters (default: 30.0)
    method=DensityMethod.RASTERIZATION,       # Computational method (default: RASTERIZATION)
    chunk_size_km=200.0,                      # Processing chunk size in km (default: 200.0)
    max_memory_gb=16.0,                       # Memory limit in GB (default: 16.0)
    parallel_workers=4,                       # Number of CPU cores (default: 4)
    no_data_value=-9999.0,                    # NoData value (default: -9999.0)
    coordinate_system_fixes=True,             # Enable coordinate fixes (default: True)
    force_single_chunk=False,                 # Force single chunk processing (default: False)
    validate_geometries=True                  # Validate input geometries (default: True)
)
```

#### Configuration Options

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `resolution` | float | 30.0 | Grid cell size in meters (3.0-1000.0) |
| `method` | DensityMethod | RASTERIZATION | Computational method |
| `chunk_size_km` | float | 200.0 | Processing chunk size in kilometers |
| `max_memory_gb` | float | 16.0 | Maximum memory usage in GB |
| `parallel_workers` | int | 4 | Number of parallel processing workers |
| `no_data_value` | float | -9999.0 | Value for areas outside ROI |
| `coordinate_system_fixes` | bool | True | Enable coordinate system corrections |
| `force_single_chunk` | bool | False | Force single chunk processing |
| `validate_geometries` | bool | True | Validate input geometries |

#### Method Options

| Method | Value | Best For | Performance |
|--------|-------|----------|-------------|
| `DensityMethod.AUTO` | "auto" | Automatic selection | Variable |
| `DensityMethod.RASTERIZATION` | "rasterization" | Most use cases | Fastest |
| `DensityMethod.VECTOR_OVERLAY` | "vector_overlay" | High precision | Moderate |
| `DensityMethod.ADAPTIVE_GRID` | "adaptive_grid" | Large areas | Memory efficient |

### WorkflowConfig Parameters

```python
# Workflow defaults (accessed via quick_planet_analysis)
config_overrides = {
    'resolution': 30.0,                       # Analysis resolution (default: 30.0)
    'cloud_cover_max': 0.2,                   # Max cloud cover (default: 0.2)
    'method': 'rasterization',                # Method string (default: 'rasterization')
    'max_scenes_footprint': 150,              # Max scenes in plots (default: 150)
    'clip_to_roi': True,                      # Clip outputs to ROI (default: True)
    'create_visualizations': True,            # Generate plots (default: True)
    'export_geotiff': True,                   # Export GeoTIFF (default: True)
    'show_plots': True                        # Display in notebooks (default: True)
}

result = quick_planet_analysis(roi, "last_month", **config_overrides)
```

## Visualization Configuration

### DensityVisualizer Parameters

```python
from planetscope_py.visualization import DensityVisualizer

visualizer = DensityVisualizer(
    figsize=(12, 8)                           # Figure size in inches (default: (12, 8))
)

# Plot configuration options
plot_options = {
    'colormap': 'viridis',                    # Colormap (default: 'viridis')
    'title': 'Custom Title',                  # Plot title
    'save_path': 'output.png',               # Save path (optional)
    'show_stats': True,                       # Show statistics (default: True)
    'clip_to_roi': True,                      # Clip to ROI (default: True)
    'show_plot': True,                        # Display plot (default: True)
    'max_scenes': 300                         # Max scenes in footprint plots
}
```

#### Visualization Options

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `figsize` | tuple | (12, 8) | Figure size in inches |
| `colormap` | str | "viridis" | Matplotlib colormap name |
| `title` | str | Auto-generated | Plot title |
| `save_path` | str | None | Path to save plot |
| `show_stats` | bool | True | Display statistics on plot |
| `clip_to_roi` | bool | True | Clip output to ROI shape |
| `show_plot` | bool | True | Display plot in notebook |
| `max_scenes` | int | 150 | Maximum scenes in footprint plots |

#### Available Colormaps

| Colormap | Best For | Style |
|----------|----------|-------|
| `"viridis"` | General use | Purple to yellow |
| `"plasma"` | High contrast | Purple to pink |
| `"inferno"` | Dark backgrounds | Black to yellow |
| `"magma"` | Publications | Black to white |
| `"jet"` | Traditional | Blue to red |
| `"hot"` | Temperature data | Black to white |

## Next Steps

- [[Visualization & Export|Visualization-&-Export]]: Enhanced visualization with coordinate fixes
- [[Computational Methods|Computational-Methods]]: Detailed method comparison
- [[High Resolution Analysis|High-Resolution-Analysis]]: Advanced 3m analysis techniques
- [[Performance Optimization|Performance-Optimization]]: Enhanced optimization strategies