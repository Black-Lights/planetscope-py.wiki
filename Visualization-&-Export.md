# Visualization & Export

PlanetScope-py provides comprehensive visualization and export capabilities for spatial density analysis results. This system creates publication-ready maps, exports GIS-compatible files, and generates detailed statistical visualizations.

## Quick Start

```python
from planetscope_py import SpatialDensityEngine, DensityConfig
from planetscope_py.visualization import DensityVisualizer
import os

# Calculate density
engine = SpatialDensityEngine(DensityConfig(resolution=30.0))
result = engine.calculate_density(scenes, roi)

# Create visualizer
visualizer = DensityVisualizer()

# Create output directory
os.makedirs("analysis_output", exist_ok=True)

# Generate comprehensive visualization
fig = visualizer.create_summary_plot(
    density_result=result,
    save_path="analysis_output/density_summary.png"
)

# Export GeoTIFF with QGIS styling
visualizer.export_density_geotiff_with_style(
    density_result=result,
    output_path="analysis_output/density_map.tif"
)

print("Visualization and export complete!")
print("Files created:")
print("  - analysis_output/density_summary.png")
print("  - analysis_output/density_map.tif")
print("  - analysis_output/density_map.qml")
```

## Summary Plot Visualization

### Four-Panel Layout

The `create_summary_plot()` function generates a comprehensive four-panel visualization:

1. **Density Map**: Spatial distribution of scene coverage
2. **Density Distribution**: Histogram showing value distribution
3. **Statistics Summary**: Key metrics table
4. **Scene Footprints**: Scene boundaries overlaid on map

```python
from planetscope_py.visualization import DensityVisualizer
from shapely.geometry import shape

# Prepare scene polygons for visualization
scene_polygons = []
for scene in scenes[:10]:  # Limit for performance
    try:
        geom = shape(scene['geometry'])
        scene_polygons.append(geom)
    except:
        continue

# Create comprehensive visualization
visualizer = DensityVisualizer()
fig = visualizer.create_summary_plot(
    density_result=result,
    scene_polygons=scene_polygons,
    roi_polygon=roi,
    save_path="density_analysis.png"
)

# Display interactively
import matplotlib.pyplot as plt
plt.show()
```

### Customization Options

```python
# Advanced visualization options
fig = visualizer.create_summary_plot(
    density_result=result,
    scene_polygons=scene_polygons,
    roi_polygon=roi,
    save_path="custom_density.png",
    
    # Customization parameters
    figsize=(16, 12),           # Figure size
    dpi=300,                    # High resolution
    colormap='viridis',         # Color scheme
    show_statistics=True,       # Include stats table
    max_scenes_display=50       # Limit scene overlay
)
```

## GeoTIFF Export

### Basic Export

```python
# Export density as GeoTIFF
visualizer.export_density_geotiff_with_style(
    density_result=result,
    output_path="density_map.tif"
)

# This creates:
# - density_map.tif (GeoTIFF file)
# - density_map.qml (QGIS style file)
```

### File Properties

The exported GeoTIFF includes:

- **Spatial Reference**: WGS84 (EPSG:4326) coordinate system
- **Data Type**: 32-bit floating point
- **NoData Value**: -9999 for areas outside ROI
- **Compression**: LZW compression for smaller file size
- **Metadata**: Analysis method, computation time, resolution

### QGIS Integration

The automatic `.qml` style file provides:

- **Color Ramp**: Viridis color scheme (dark blue to yellow)
- **Value Ranges**: Automatically scaled to data range
- **Transparency**: NoData areas are transparent
- **Legend**: Properly labeled density values

```python
# Load in QGIS:
# 1. Load the .tif file
# 2. The .qml style is automatically applied
# 3. Adjust legend and colors as needed
```

## Advanced Visualization

### Custom Color Schemes

```python
# Export with different color schemes
colormap_options = ['viridis', 'plasma', 'inferno', 'magma', 'jet', 'hot']

for cmap in colormap_options:
    visualizer.export_density_geotiff_with_style(
        density_result=result,
        output_path=f"density_{cmap}.tif",
        colormap=cmap
    )
```

### High-Resolution Export

```python
# High-resolution visualization for publications
fig = visualizer.create_summary_plot(
    density_result=result,
    save_path="publication_figure.png",
    figsize=(20, 16),          # Large figure
    dpi=600,                   # Publication quality
    bbox_inches='tight'        # Tight layout
)
```

### Statistical Plots

```python
# Create detailed statistical visualizations
import matplotlib.pyplot as plt
import numpy as np

# Extract density data
valid_data = result.density_array[result.density_array != result.stats.get('no_data_value', -9999)]

# Create statistical plots
fig, axes = plt.subplots(2, 2, figsize=(12, 10))

# Histogram
axes[0, 0].hist(valid_data, bins=20, alpha=0.7, color='skyblue')
axes[0, 0].set_title('Density Distribution')
axes[0, 0].set_xlabel('Scene Count per Cell')
axes[0, 0].set_ylabel('Frequency')

# Box plot
axes[0, 1].boxplot(valid_data)
axes[0, 1].set_title('Density Statistics')
axes[0, 1].set_ylabel('Scene Count per Cell')

# Cumulative distribution
sorted_data = np.sort(valid_data)
cumulative = np.arange(1, len(sorted_data) + 1) / len(sorted_data)
axes[1, 0].plot(sorted_data, cumulative)
axes[1, 0].set_title('Cumulative Distribution')
axes[1, 0].set_xlabel('Scene Count per Cell')
axes[1, 0].set_ylabel('Cumulative Probability')

# Summary statistics
stats_text = f"""
Mean: {result.stats['mean']:.2f}
Median: {result.stats['median']:.2f}
Std Dev: {result.stats['std']:.2f}
Min: {result.stats['min']:.0f}
Max: {result.stats['max']:.0f}
"""
axes[1, 1].text(0.1, 0.5, stats_text, fontsize=12, verticalalignment='center')
axes[1, 1].set_title('Summary Statistics')
axes[1, 1].axis('off')

plt.tight_layout()
plt.savefig('density_statistics.png', dpi=300, bbox_inches='tight')
plt.show()
```

## Comparison Visualizations

### Method Comparison

```python
# Compare results from different methods
methods = [DensityMethod.RASTERIZATION, DensityMethod.VECTOR_OVERLAY]
results = {}

for method in methods:
    config = DensityConfig(method=method, resolution=100.0)
    engine = SpatialDensityEngine(config)
    results[method.value] = engine.calculate_density(scenes, roi)

# Create comparison visualization
fig, axes = plt.subplots(1, len(methods), figsize=(15, 6))

for i, (method_name, result) in enumerate(results.items()):
    im = axes[i].imshow(
        result.density_array, 
        cmap='viridis',
        extent=result.bounds
    )
    axes[i].set_title(f'{method_name.title()}\n'
                     f'Time: {result.computation_time:.2f}s')
    axes[i].set_xlabel('Longitude')
    axes[i].set_ylabel('Latitude')
    
    # Add colorbar
    plt.colorbar(im, ax=axes[i], label='Scene Count')

plt.tight_layout()
plt.savefig('method_comparison.png', dpi=300, bbox_inches='tight')
plt.show()
```

### Resolution Comparison

```python
# Compare different resolutions
resolutions = [100, 50, 30, 10]
resolution_results = {}

for res in resolutions:
    config = DensityConfig(resolution=res, method=DensityMethod.RASTERIZATION)
    engine = SpatialDensityEngine(config)
    resolution_results[res] = engine.calculate_density(scenes, roi)

# Create multi-resolution visualization
fig, axes = plt.subplots(2, 2, figsize=(12, 10))
axes = axes.flatten()

for i, (res, result) in enumerate(resolution_results.items()):
    im = axes[i].imshow(result.density_array, cmap='viridis')
    axes[i].set_title(f'{res}m Resolution\n'
                     f'{result.grid_info["width"]}×{result.grid_info["height"]} cells')
    plt.colorbar(im, ax=axes[i], label='Scene Count')

plt.tight_layout()
plt.savefig('resolution_comparison.png', dpi=300, bbox_inches='tight')
plt.show()
```

## Export Formats

### GeoTIFF Export Options

```python
# Basic GeoTIFF export
visualizer.export_density_geotiff_with_style(
    density_result=result,
    output_path="basic_density.tif"
)

# Advanced GeoTIFF export with custom compression
import rasterio

with rasterio.open(
    "custom_density.tif",
    'w',
    driver='GTiff',
    height=result.density_array.shape[0],
    width=result.density_array.shape[1],
    count=1,
    dtype=result.density_array.dtype,
    crs=result.crs,
    transform=result.transform,
    compress='lzw',           # LZW compression
    predictor=2,              # Horizontal differencing
    tiled=True,               # Tiled format
    blockxsize=512,           # Tile size
    blockysize=512,
    nodata=-9999.0
) as dst:
    dst.write(result.density_array, 1)
    
    # Add custom metadata
    dst.update_tags(
        title="PlanetScope Scene Density",
        description="Scene overlap density analysis",
        method=result.method_used.value,
        resolution=f"{result.grid_info.get('resolution', 'unknown')}m",
        computation_time=f"{result.computation_time:.2f}s",
        scenes_analyzed=len(scenes),
        analysis_date=datetime.now().isoformat()
    )
```

### NumPy Array Export

```python
# Export as NumPy arrays for further analysis
import numpy as np

# Save density array
np.save('density_array.npy', result.density_array)

# Save with metadata
np.savez('density_analysis.npz',
    density=result.density_array,
    transform=result.transform,
    bounds=result.bounds,
    stats=result.stats,
    grid_info=result.grid_info
)

# Load back
data = np.load('density_analysis.npz', allow_pickle=True)
density_array = data['density']
stats = data['stats'].item()
```

### CSV Export

```python
# Export statistics as CSV
import pandas as pd

# Create statistics DataFrame
stats_df = pd.DataFrame([{
    'method': result.method_used.value,
    'resolution_m': result.grid_info.get('resolution', 'unknown'),
    'grid_width': result.grid_info['width'],
    'grid_height': result.grid_info['height'],
    'total_cells': result.grid_info['width'] * result.grid_info['height'],
    'computation_time_s': result.computation_time,
    'min_density': result.stats['min'],
    'max_density': result.stats['max'],
    'mean_density': result.stats['mean'],
    'std_density': result.stats['std'],
    'median_density': result.stats['median']
}])

stats_df.to_csv('density_statistics.csv', index=False)

# Export grid coordinates and values
def export_grid_csv(result, output_path):
    """Export grid cell coordinates and density values as CSV."""
    from rasterio.transform import xy
    
    rows, cols = np.where(result.density_array != -9999)
    densities = result.density_array[rows, cols]
    
    # Convert pixel coordinates to geographic coordinates
    x_coords, y_coords = xy(result.transform, rows, cols)
    
    # Create DataFrame
    grid_df = pd.DataFrame({
        'x': x_coords,
        'y': y_coords,
        'density': densities
    })
    
    grid_df.to_csv(output_path, index=False)
    return grid_df

# Export grid data
grid_data = export_grid_csv(result, 'grid_density.csv')
print(f"Exported {len(grid_data)} grid cells to CSV")
```

## Interactive Visualization

### Matplotlib Interactive

```python
# Create interactive matplotlib visualization
import matplotlib.pyplot as plt
from matplotlib.widgets import Slider

fig, ax = plt.subplots(figsize=(10, 8))
plt.subplots_adjust(bottom=0.15)

# Initial plot
im = ax.imshow(result.density_array, cmap='viridis', extent=result.bounds)
ax.set_title('Interactive Density Map')
ax.set_xlabel('Longitude')
ax.set_ylabel('Latitude')

# Add colorbar
cbar = plt.colorbar(im, ax=ax, label='Scene Count')

# Add threshold slider
ax_threshold = plt.axes([0.2, 0.02, 0.5, 0.03])
threshold_slider = Slider(
    ax_threshold, 'Min Density', 
    result.stats['min'], result.stats['max'], 
    valinit=result.stats['min']
)

def update_threshold(val):
    threshold = threshold_slider.val
    masked_array = np.ma.masked_where(
        result.density_array < threshold, 
        result.density_array
    )
    im.set_array(masked_array)
    fig.canvas.draw()

threshold_slider.on_changed(update_threshold)
plt.show()
```

### Web-Based Visualization (Optional)

```python
# Export for web visualization (requires folium)
try:
    import folium
    from folium import plugins
    
    def create_web_map(result, output_path="density_map.html"):
        """Create interactive web map using Folium."""
        
        # Calculate map center
        center_lat = (result.bounds[1] + result.bounds[3]) / 2
        center_lon = (result.bounds[0] + result.bounds[2]) / 2
        
        # Create base map
        m = folium.Map(
            location=[center_lat, center_lon],
            zoom_start=10,
            tiles='OpenStreetMap'
        )
        
        # Add density overlay (simplified for web)
        # Note: This is a simplified example - full implementation
        # would require converting raster to vector format
        
        # Add ROI boundary
        roi_coords = [
            [result.bounds[1], result.bounds[0]],  # SW
            [result.bounds[3], result.bounds[0]],  # NW
            [result.bounds[3], result.bounds[2]],  # NE
            [result.bounds[1], result.bounds[2]]   # SE
        ]
        
        folium.Polygon(
            locations=roi_coords,
            popup=f'Analysis Area\nGrid: {result.grid_info["width"]}×{result.grid_info["height"]}',
            color='red',
            weight=2,
            fillOpacity=0.1
        ).add_to(m)
        
        # Save map
        m.save(output_path)
        return m
    
    # Create web map
    web_map = create_web_map(result, "interactive_density_map.html")
    print("Interactive web map created: interactive_density_map.html")
    
except ImportError:
    print("Folium not available - install with: pip install folium")
```

## Batch Visualization

### Multiple Results

```python
# Visualize multiple analysis results
def batch_visualize(results_dict, output_dir="batch_output"):
    """Create visualizations for multiple analysis results."""
    import os
    
    os.makedirs(output_dir, exist_ok=True)
    visualizer = DensityVisualizer()
    
    for name, result in results_dict.items():
        # Summary plot
        visualizer.create_summary_plot(
            density_result=result,
            save_path=f"{output_dir}/{name}_summary.png"
        )
        
        # GeoTIFF export
        visualizer.export_density_geotiff_with_style(
            density_result=result,
            output_path=f"{output_dir}/{name}_density.tif"
        )
        
        print(f"Exported: {name}")
    
    print(f"Batch visualization complete: {output_dir}/")

# Example usage
results = {
    'method_rasterization': raster_result,
    'method_vector_overlay': vector_result,
    'resolution_30m': result_30m,
    'resolution_100m': result_100m
}

batch_visualize(results)
```

## Quality Control

### Validation Plots

```python
def create_validation_plots(result, scenes, roi):
    """Create plots for quality control and validation."""
    
    fig, axes = plt.subplots(2, 2, figsize=(12, 10))
    
    # 1. Data coverage map
    coverage_mask = result.density_array != -9999
    axes[0, 0].imshow(coverage_mask, cmap='RdYlBu', extent=result.bounds)
    axes[0, 0].set_title('Data Coverage')
    axes[0, 0].set_xlabel('Longitude')
    axes[0, 0].set_ylabel('Latitude')
    
    # 2. Density vs scene count validation
    total_scenes = len(scenes)
    total_cells = np.sum(coverage_mask)
    expected_mean = total_scenes  # Rough estimate
    actual_mean = result.stats['mean']
    
    axes[0, 1].bar(['Expected', 'Actual'], [expected_mean, actual_mean])
    axes[0, 1].set_title('Mean Density Validation')
    axes[0, 1].set_ylabel('Average Scenes per Cell')
    
    # 3. Spatial distribution
    valid_data = result.density_array[coverage_mask]
    axes[1, 0].hist(valid_data, bins=20, alpha=0.7)
    axes[1, 0].axvline(result.stats['mean'], color='red', linestyle='--', label='Mean')
    axes[1, 0].axvline(result.stats['median'], color='orange', linestyle='--', label='Median')
    axes[1, 0].set_title('Density Distribution')
    axes[1, 0].set_xlabel('Scene Count per Cell')
    axes[1, 0].legend()
    
    # 4. Grid quality metrics
    edge_effects = np.sum(result.density_array == 0) if 0 in valid_data else 0
    edge_percentage = edge_effects / total_cells * 100
    
    quality_metrics = [
        f"Total cells: {total_cells:,}",
        f"Valid cells: {len(valid_data):,}",
        f"Edge effects: {edge_percentage:.1f}%",
        f"Method: {result.method_used.value}",
        f"Resolution: {result.grid_info.get('resolution', 'N/A')}m"
    ]
    
    axes[1, 1].text(0.1, 0.5, '\n'.join(quality_metrics), 
                   fontsize=10, verticalalignment='center')
    axes[1, 1].set_title('Quality Metrics')
    axes[1, 1].axis('off')
    
    plt.tight_layout()
    plt.savefig('validation_plots.png', dpi=300, bbox_inches='tight')
    plt.show()

# Create validation plots
create_validation_plots(result, scenes, roi)
```

## Next Steps

- **[Spatial Density Analysis](Spatial-Density-Analysis)**: Return to main spatial analysis guide
- **[Computational Methods](Computational-Methods)**: Understanding the analysis methods
- **[High Resolution Analysis](High-Resolution-Analysis)**: Advanced high-resolution techniques
- **[Spatial Analysis Examples](Spatial-Analysis-Examples)**: Complete workflow examples
- **[Spatial Analysis API Reference](Spatial-Analysis-API-Reference)**: Detailed API documentation