# Computational Methods

PlanetScope-py implements three distinct computational methods for spatial density analysis, each optimized for different scenarios. Understanding these methods helps you choose the right approach for your specific use case.

## Method Comparison Overview

| Method | Speed | Memory | Precision | Best For |
|--------|-------|--------|-----------|----------|
| **Rasterization** | Fastest | Low | High | Most use cases, high-resolution |
| **Vector Overlay** | Moderate | High | Highest | Complex geometries, precision-critical |
| **Adaptive Grid** | Variable | Lowest | Good | Large areas, memory constraints |

## 1. Rasterization Method

### How It Works

The rasterization method converts scene polygons into a raster (grid) format and uses fast array operations to calculate density:

1. **Create Grid**: Generate a regular grid covering the ROI
2. **Rasterize Scenes**: Convert each scene polygon to grid cells
3. **Sum Overlaps**: Count scenes per cell using array operations
4. **Generate Statistics**: Calculate density statistics

### Advantages

- **Speed**: Fastest method (0.01-0.1 seconds for typical datasets)
- **Memory Efficient**: Minimal memory overhead for regular grids
- **Scalable**: Handles high-resolution grids efficiently
- **Reliable**: Consistent performance across different datasets

### When to Use

- **Default choice** for most applications
- **High-resolution analysis** (3m, 10m, 30m grids)
- **Regular geometries** (rectangular, square ROIs)
- **Performance-critical** applications
- **Large number of scenes** (>100 scenes)

### Example Usage

```python
from planetscope_py import SpatialDensityEngine, DensityConfig, DensityMethod

# Configure for rasterization
config = DensityConfig(
    method=DensityMethod.RASTERIZATION,
    resolution=30.0,
    parallel_workers=4
)

engine = SpatialDensityEngine(config)
result = engine.calculate_density(scenes, roi)

print(f"Method used: {result.method_used.value}")  # 'rasterization'
print(f"Computation time: {result.computation_time:.3f}s")
```

### Performance Characteristics

```python
# Performance test with Milan dataset (43 scenes, 355 km²)
Resolution    Grid Size      Time      Performance
100m         266×133        0.03s     500,000+ cells/sec
30m          888×444        0.06s     2,600,000+ cells/sec  
10m          2,665×1,333    0.15s     23,700,000+ cells/sec
3m           8,870×4,435    0.45s     87,000,000+ cells/sec
```

## 2. Vector Overlay Method

### How It Works

The vector overlay method performs precise geometric operations between scene polygons and grid cells:

1. **Create Grid**: Generate grid cells as individual polygons
2. **Spatial Index**: Build spatial index for efficient queries
3. **Intersection**: Test each grid cell against each scene polygon
4. **Count Overlaps**: Accumulate scene counts per cell
5. **Generate Statistics**: Calculate final density values

### Advantages

- **Highest Precision**: Exact geometric calculations
- **Complex Geometries**: Handles irregular shapes perfectly
- **Flexible**: Works with any geometry type
- **Accurate**: No approximation errors

### When to Use

- **Precision-critical analysis** requiring exact results
- **Complex geometries** (irregular ROIs, complex scene shapes)
- **Small to medium datasets** (<500 scenes)
- **Quality assessment** where accuracy is paramount
- **Research applications** requiring exact measurements

### Example Usage

```python
# Configure for vector overlay
config = DensityConfig(
    method=DensityMethod.VECTOR_OVERLAY,
    resolution=100.0,
    parallel_workers=2  # Fewer workers due to memory usage
)

engine = SpatialDensityEngine(config)
result = engine.calculate_density(scenes, roi)

print(f"Method used: {result.method_used.value}")  # 'vector_overlay'
print(f"Precision: Exact geometric calculations")
```

### Performance Characteristics

```python
# Performance with Milan dataset (43 scenes, 355 km²)
Resolution    Grid Size      Time      Intersections/sec
100m         267×134        53s       29,000
50m          533×267        203s      35,000
30m          889×445        >300s     33,000
```

### Memory Usage

Vector overlay uses more memory due to:
- **Spatial indexing** structures
- **Polygon objects** in memory
- **Intermediate results** storage

```python
# Memory optimization for vector overlay
config = DensityConfig(
    method=DensityMethod.VECTOR_OVERLAY,
    resolution=100.0,     # Use moderate resolution
    max_memory_gb=16.0,   # Increase memory limit
    parallel_workers=2    # Limit parallel processing
)
```

## 3. Adaptive Grid Method

### How It Works

The adaptive grid method uses hierarchical refinement to balance speed and accuracy:

1. **Coarse Grid**: Start with large cells (4× target resolution)
2. **Initial Density**: Calculate scene counts for coarse cells
3. **Identify Hotspots**: Find cells with high density or variance
4. **Refine Recursively**: Split high-activity cells into smaller cells
5. **Stop Condition**: Continue until target resolution or max levels
6. **Generate Output**: Create final density grid

### Advantages

- **Memory Efficient**: Minimal memory usage for large areas
- **Adaptive**: Focuses computation on important areas
- **Scalable**: Handles very large ROIs efficiently
- **Intelligent**: Automatic refinement based on data patterns

### When to Use

- **Large areas** (>1000 km², continental scale)
- **Memory-constrained** systems
- **Sparse data** (most area has no coverage)
- **Variable density** patterns
- **Exploratory analysis** of large regions

### Example Usage

```python
# Configure for adaptive grid
config = DensityConfig(
    method=DensityMethod.ADAPTIVE_GRID,
    resolution=100.0,      # Target resolution
    max_memory_gb=8.0,     # Memory constraint
    parallel_workers=4
)

engine = SpatialDensityEngine(config)
result = engine.calculate_density(scenes, large_roi)

print(f"Method used: {result.method_used.value}")  # 'adaptive_grid'
print(f"Refinement info: {result.grid_info}")
```

### Hierarchical Processing

```python
# Example adaptive grid output
{
    'method_used': 'adaptive_grid',
    'grid_info': {
        'width': 133,
        'height': 66,
        'output_resolution': 200.0,
        'max_level': 2,
        'total_cells': 8978,
        'level_statistics': {
            'level_0': {'cell_count': 2278, 'resolution_m': 400.0},
            'level_1': {'cell_count': 2278, 'resolution_m': 200.0},
            'level_2': {'cell_count': 9112, 'resolution_m': 100.0}
        }
    }
}
```

## Automatic Method Selection

### Selection Logic

When using `DensityMethod.AUTO`, the engine selects the optimal method based on:

```python
def select_method(scenes, roi, resolution):
    # Calculate characteristics
    roi_area_km2 = calculate_area(roi)
    scene_count = len(scenes)
    estimated_raster_mb = estimate_memory(roi, resolution)
    
    # Selection logic
    if estimated_raster_mb > memory_limit * 0.5:
        return "adaptive_grid"    # Large memory requirement
    elif scene_count > 1000:
        return "rasterization"    # Many scenes
    elif roi_area_km2 > 1000:
        return "adaptive_grid"    # Large area
    else:
        return "vector_overlay"   # Standard case
```

### Selection Examples

```python
# Small ROI, few scenes → Vector Overlay
roi = box(9.1, 45.4, 9.2, 45.5)  # 100 km²
scenes = 25
# Selected: vector_overlay

# Medium ROI, many scenes → Rasterization  
roi = box(9.0, 45.0, 9.5, 45.8)  # 2000 km²
scenes = 150
# Selected: rasterization

# Large ROI, any scenes → Adaptive Grid
roi = box(8.0, 44.0, 12.0, 47.0)  # 50,000 km²
scenes = 500
# Selected: adaptive_grid
```

## Performance Benchmarks

### Speed Comparison

```python
# Benchmark results (Milan dataset: 43 scenes, 355 km²)
Method              100m Grid    50m Grid     30m Grid
Rasterization      0.03s        0.06s        0.09s
Vector Overlay     53s          203s         >300s
Adaptive Grid      9s           15s          25s
```

### Accuracy Comparison

All methods produce equivalent results for regular grids:

```python
# Density statistics comparison (same dataset)
Method              Min   Max   Mean   Std
Rasterization      12    21    16.2   1.8
Vector Overlay     13    21    16.3   1.7  
Adaptive Grid      12    21    16.2   1.8
```

### Memory Usage

```python
# Memory usage (Milan ROI at different resolutions)
Resolution    Rasterization    Vector Overlay    Adaptive Grid
100m         0.1 MB           2.5 MB            0.8 MB
50m          1.5 MB           12 MB             1.2 MB  
30m          14 MB            45 MB             3.5 MB
10m          150 MB           500 MB            25 MB
3m           1.5 GB           5.5 GB            180 MB
```

## Choosing the Right Method

### Decision Matrix

Use this decision tree to select the optimal method:

```
1. Is your ROI > 1000 km²?
   YES → Use Adaptive Grid
   NO → Continue to 2

2. Do you have > 500 scenes?
   YES → Use Rasterization
   NO → Continue to 3

3. Do you need maximum precision?
   YES → Use Vector Overlay
   NO → Continue to 4

4. Is your grid resolution < 10m?
   YES → Use Rasterization
   NO → Use Auto Selection
```

### Quick Reference Guide

| Scenario | Recommended Method | Configuration |
|----------|-------------------|---------------|
| **Quick analysis** | Rasterization | `resolution=100, method=RASTERIZATION` |
| **High precision** | Vector Overlay | `resolution=30, method=VECTOR_OVERLAY` |
| **Large areas** | Adaptive Grid | `resolution=100, method=ADAPTIVE_GRID` |
| **High resolution** | Rasterization | `resolution=3, method=RASTERIZATION` |
| **Default workflow** | Auto | `resolution=30, method=AUTO` |

## Method-Specific Optimization

### Rasterization Optimization

```python
# Optimized rasterization configuration
config = DensityConfig(
    method=DensityMethod.RASTERIZATION,
    resolution=30.0,
    parallel_workers=8,        # Use all CPU cores
    max_memory_gb=32.0,        # Allow high memory usage
    chunk_size_km=100.0        # Large chunks for efficiency
)

# Performance tips:
# - Higher parallel_workers improves speed
# - Larger chunks reduce overhead
# - More memory allows larger grids
```

### Vector Overlay Optimization

```python
# Optimized vector overlay configuration
config = DensityConfig(
    method=DensityMethod.VECTOR_OVERLAY,
    resolution=100.0,          # Use moderate resolution
    parallel_workers=2,        # Limit to reduce memory usage
    max_memory_gb=16.0,        # Ensure sufficient memory
    chunk_size_km=25.0         # Smaller chunks for memory control
)

# Performance tips:
# - Use moderate resolution (50-100m)
# - Limit parallel workers to control memory
# - Monitor memory usage during processing
# - Consider rasterization for high-resolution needs
```

### Adaptive Grid Optimization

```python
# Optimized adaptive grid configuration
config = DensityConfig(
    method=DensityMethod.ADAPTIVE_GRID,
    resolution=100.0,          # Target resolution
    max_memory_gb=8.0,         # Conservative memory limit
    parallel_workers=4,        # Moderate parallelization
    chunk_size_km=50.0         # Balance chunk size
)

# The adaptive grid engine automatically tunes:
# - Base resolution (4× target resolution)
# - Refinement levels (typically 2-3 levels)
# - Refinement thresholds (density and variance)
# - Stop conditions (target resolution reached)
```

## Advanced Configuration

### Custom Adaptive Grid Parameters

```python
from planetscope_py.adaptive_grid import AdaptiveGridConfig

# Advanced adaptive grid configuration
adaptive_config = AdaptiveGridConfig(
    base_resolution=400.0,     # Starting resolution
    min_resolution=50.0,       # Finest resolution
    max_resolution=1600.0,     # Coarsest resolution
    refinement_factor=2,       # Subdivision factor
    max_levels=4,              # Maximum refinement levels
    density_threshold=5.0,     # Scenes per cell to trigger refinement
    variance_threshold=2.0     # Variance threshold for refinement
)

# Apply to density engine (advanced usage)
from planetscope_py.adaptive_grid import AdaptiveGridEngine
adaptive_engine = AdaptiveGridEngine(adaptive_config)
```

### Memory Management

```python
# Calculate memory requirements
def estimate_memory_usage(roi, resolution):
    """Estimate memory usage for different methods."""
    from planetscope_py.utils import calculate_area_km2
    
    area_km2 = calculate_area_km2(roi)
    cells = area_km2 * (1000 / resolution) ** 2
    
    # Memory estimates (MB)
    rasterization_mb = cells * 4 / (1024**2)  # 4 bytes per float32
    vector_overlay_mb = rasterization_mb * 8   # ~8× overhead
    adaptive_grid_mb = rasterization_mb * 0.3  # ~30% of full grid
    
    return {
        'rasterization': rasterization_mb,
        'vector_overlay': vector_overlay_mb,
        'adaptive_grid': adaptive_grid_mb
    }

# Example usage
roi = box(9.0, 45.0, 9.5, 45.5)  # Large Milan area
memory_est = estimate_memory_usage(roi, resolution=10.0)
print(f"Estimated memory at 10m resolution:")
for method, mb in memory_est.items():
    print(f"  {method}: {mb:.1f} MB")
```

## Troubleshooting Performance Issues

### Common Issues and Solutions

#### Slow Vector Overlay
```python
# Problem: Vector overlay taking too long
# Solution: Use rasterization or reduce resolution

# Instead of:
config = DensityConfig(
    method=DensityMethod.VECTOR_OVERLAY,
    resolution=10.0  # Too fine for vector overlay
)

# Try:
config = DensityConfig(
    method=DensityMethod.RASTERIZATION,  # Much faster
    resolution=10.0
)
# Or:
config = DensityConfig(
    method=DensityMethod.VECTOR_OVERLAY,
    resolution=50.0  # Coarser resolution
)
```

#### Memory Errors
```python
# Problem: Out of memory errors
# Solution: Reduce resolution or use adaptive grid

try:
    result = engine.calculate_density(scenes, roi)
except MemoryError:
    # Fallback configuration
    config = DensityConfig(
        method=DensityMethod.ADAPTIVE_GRID,  # Most memory efficient
        resolution=100.0,                    # Coarser resolution
        max_memory_gb=8.0,                   # Conservative limit
        chunk_size_km=25.0                   # Smaller chunks
    )
    engine = SpatialDensityEngine(config)
    result = engine.calculate_density(scenes, roi)
```

#### Adaptive Grid Not Refining
```python
# Problem: Adaptive grid stops at coarse resolution
# Reason: No areas meet refinement criteria

# Check refinement parameters
print(f"Density threshold: {config.density_threshold}")
print(f"Variance threshold: {config.variance_threshold}")

# Adjust thresholds for more refinement
from planetscope_py.adaptive_grid import AdaptiveGridConfig
config = AdaptiveGridConfig(
    density_threshold=2.0,     # Lower threshold
    variance_threshold=1.0,    # Lower variance threshold
    max_levels=5               # Allow more levels
)
```

## Integration with Other Components

### Combining with Metadata Analysis

```python
from planetscope_py import MetadataProcessor

# Filter scenes by quality before density analysis
processor = MetadataProcessor()
assessment = processor.assess_coverage_quality(scenes, roi)

# Use only high-quality scenes for density analysis
high_quality_scenes = [
    scene for scene in scenes 
    if processor.extract_scene_metadata(scene)['overall_quality'] > 0.8
]

# Calculate density with quality-filtered scenes
result = engine.calculate_density(high_quality_scenes, roi)
```

### Performance Monitoring

```python
import time
import psutil

def monitor_performance(engine, scenes, roi):
    """Monitor performance during density calculation."""
    # Memory before
    memory_before = psutil.Process().memory_info().rss / 1024**2
    
    # Time calculation
    start_time = time.time()
    result = engine.calculate_density(scenes, roi)
    elapsed_time = time.time() - start_time
    
    # Memory after
    memory_after = psutil.Process().memory_info().rss / 1024**2
    memory_used = memory_after - memory_before
    
    # Performance metrics
    total_cells = result.grid_info['width'] * result.grid_info['height']
    cells_per_second = total_cells / elapsed_time
    
    print(f"Performance Report:")
    print(f"  Method: {result.method_used.value}")
    print(f"  Time: {elapsed_time:.2f}s")
    print(f"  Memory used: {memory_used:.1f} MB")
    print(f"  Cells processed: {total_cells:,}")
    print(f"  Performance: {cells_per_second:,.0f} cells/second")
    
    return result

# Usage
result = monitor_performance(engine, scenes, roi)
```

## Next Steps

- **[Spatial Density Analysis](Spatial-Density-Analysis)**: Return to main spatial analysis guide
- **[Performance Optimization](Performance-Optimization)**: Advanced performance tuning
- **[High Resolution Analysis](High-Resolution-Analysis)**: 3m grid analysis techniques
- **[Visualization & Export](Visualization-&-Export)**: Export and visualize results
- **[Spatial Analysis Examples](Spatial-Analysis-Examples)**: Complete workflow examples