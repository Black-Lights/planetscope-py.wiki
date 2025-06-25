# Interactive Manager and Preview Manager

![PlanetScope-py Logo](https://raw.githubusercontent.com/Black-Lights/planetscope-py/main/docs/images/icon.svg)

*Simple, user-friendly interactive tools for satellite imagery analysis*

## Table of Contents
- [Overview](#overview)
- [Quick Start Guide](#quick-start-guide)
- [Interactive Manager](#interactive-manager)
- [Preview Manager](#preview-manager)
- [Additional Functions](#additional-functions)
- [Integration Workflows](#integration-workflows)
- [Images and Screenshots](#images-and-screenshots)
- [Troubleshooting](#troubleshooting)
- [Advanced Usage](#advanced-usage)

## Overview

PlanetScope-py provides **simple, user-friendly interactive visualization tools** that make satellite imagery analysis accessible to everyone:

- **Interactive Manager**: Select regions of interest (ROI) by drawing on maps - no need to manually code coordinates
- **Preview Manager**: See actual Planet satellite imagery before analysis - preview what you're working with

![Workflow Overview](https://raw.githubusercontent.com/Black-Lights/planetscope-py/main/docs/images/workflow-overview.svg)

**Why use these tools?**
- **Visual ROI Selection**: Draw polygons on maps instead of coding coordinates
- **Imagery Preview**: See actual satellite data before downloading or analysis
- **Quality Filtering**: Apply cloud cover filters and see results instantly
- **Jupyter Integration**: Everything works seamlessly in notebooks
- **Export Options**: Save ROI in multiple formats (GeoJSON, Shapefile, Shapely objects)

## Quick Start Guide

### 1. Interactive ROI Selection
```python
from planetscope_py import jupyter_roi_selector

# Create interactive map for drawing ROI
map_obj = jupyter_roi_selector("milan")
map_obj  # Draw your polygon and export as 'roi_selection.geojson'
```

![Interactive ROI Selection](https://raw.githubusercontent.com/Black-Lights/planetscope-py/main/docs/images/interactive-roi-selection.png)

### 2. Preview Satellite Imagery
```python
from planetscope_py import quick_preview_with_shapely, PlanetScopeQuery
from planetscope_py import jupyter_get_shapely_roi

roi_polygon = jupyter_get_shapely_roi("roi_selection.geojson")
print(f"ROI type: {type(roi_polygon)}")

query = PlanetScopeQuery()
preview_map = quick_preview_with_shapely(
    query, roi_polygon, "2025-01-01/2025-01-31",
    max_scenes=20, cloud_cover_max=0.0  # Zero cloud cover
)
preview_map
```

![Satellite Preview](https://raw.githubusercontent.com/Black-Lights/planetscope-py/main/docs/images/satellite-preview.png)

### 3. Run Analysis
```python
from planetscope_py import jupyter_quick_analysis

result = jupyter_quick_analysis(
    "roi_selection.geojson", "2025-01-01/2025-01-31", "spatial"
)
print(f"Found {result['scenes_found']} scenes")
```

## Interactive Manager

### Installation
```bash
pip install folium shapely geopandas
```

### Core Functions

#### 1. `jupyter_roi_selector(location, instructions=True)`
**Purpose**: Create Jupyter-optimized ROI selector for easy drawing

```python
from planetscope_py import jupyter_roi_selector

# Quick maps for common locations
milan_map = jupyter_roi_selector("milan")
london_map = jupyter_roi_selector("london")
sf_map = jupyter_roi_selector("sf")
```

**Available locations**: milan, rome, london, sf, paris, berlin, tokyo, sydney

#### 2. `jupyter_get_shapely_roi(geojson_file)`
**Purpose**: Convert exported GeoJSON to Shapely polygon

```python
from planetscope_py import jupyter_get_shapely_roi

# Load ROI from exported file
roi_polygon = jupyter_get_shapely_roi("roi_selection.geojson")
print(f"ROI area: {roi_polygon.area:.6f} square degrees")
```

#### 3. `create_shapely_polygon_from_coords(coordinates)`
**Purpose**: Create Shapely polygon from coordinate list

```python
from planetscope_py import create_shapely_polygon_from_coords

coords = [[9.1, 45.4], [9.2, 45.4], [9.2, 45.5], [9.1, 45.5], [9.1, 45.4]]
polygon = create_shapely_polygon_from_coords(coords)
```

#### 4. `export_shapely_objects(polygons, output_dir)`
**Purpose**: Export Shapely polygons to multiple formats

```python
from planetscope_py import export_shapely_objects

exported = export_shapely_objects([roi_polygon])
print(f"Exported as: {list(exported.keys())}")
# Output: ['geojson', 'shapefile', 'shapely_polygons', 'wkt', 'python_code']
```

### InteractiveManager Class

#### Core Methods
```python
from planetscope_py import InteractiveManager

manager = InteractiveManager(center_location=(45.4642, 9.1900))

# Create maps
basic_map = manager.create_selection_map()
instructional_map = manager.display_map_with_instructions()
preset_map = manager.create_preset_locations_map()

# Work with ROI
polygons = manager.load_roi_from_file("roi.geojson")
exported = manager.export_roi_to_formats()
roi = manager.get_single_shapely_polygon()
```

#### NEW: Enhanced Export Methods
```python
# Load Shapely objects directly
manager.load_shapely_polygons([polygon1, polygon2])

# Get ROI in different formats
shapely_list = manager.get_shapely_polygons()
single_polygon = manager.get_single_shapely_polygon(union_if_multiple=True)

# Quick analysis from manager
result = manager.quick_roi_analysis("last_month", "spatial")
```

### Missing Functions Added

#### 1. `quick_roi_map(location)`
**Purpose**: Quick ROI selection map for common locations

```python
from planetscope_py import quick_roi_map

# Create quick maps
milan_map = quick_roi_map("milan")
tokyo_map = quick_roi_map("tokyo")
```

#### 2. `create_roi_selector(center_location)`
**Purpose**: Create InteractiveManager instance

```python
from planetscope_py import create_roi_selector

selector = create_roi_selector(center_location=(40.7128, -74.0060))  # NYC
map_obj = selector.display_map_with_instructions()
```

#### 3. `display_jupyter_workflow_example()`
**Purpose**: Show complete workflow guide in Jupyter

```python
from planetscope_py import display_jupyter_workflow_example

display_jupyter_workflow_example()  # Shows interactive HTML guide
```

## Preview Manager

### Core Functions

#### 1. `quick_preview_with_shapely(query, roi_polygon, time_period, **kwargs)`
**Purpose**: Quick preview with quality filtering

```python
from planetscope_py import quick_preview_with_shapely, PlanetScopeQuery

query = PlanetScopeQuery()
preview_map = quick_preview_with_shapely(
    query, roi_polygon, "2025-01-01/2025-01-31",
    max_scenes=20,
    cloud_cover_max=0.0,        # Zero cloud cover
    sun_elevation_min=40,       # Good lighting
    quality_category="standard" # Standard quality
)
```

#### 2. `create_scene_preview_map(roi, time_period, max_scenes, **kwargs)`
**Purpose**: High-level preview function accepting various ROI formats

```python
from planetscope_py import create_scene_preview_map

# From file
preview_map = create_scene_preview_map(
    "roi_selection.geojson", "last_month", max_scenes=15
)

# From Shapely polygon
preview_map = create_scene_preview_map(
    roi_polygon, "2025-01-01/2025-01-31", cloud_cover_max=0.0
)
```

### PreviewManager Class

#### Core Methods
```python
from planetscope_py import PreviewManager, PlanetScopeQuery

query = PlanetScopeQuery()
preview = PreviewManager(query)

# Generate tile URLs
tile_urls = preview.generate_tile_urls(scene_ids)

# Create interactive maps
preview_map = preview.create_interactive_map(results, roi_polygon, max_scenes=10)

# Save maps
filename = preview.save_interactive_map(preview_map, "preview.html")

# Static tiles
static_tiles = preview.get_static_tile_urls(scene_ids, zoom_level=12)
```

#### NEW: Enhanced Methods
```python
# Load ROI from various sources
roi_polygon = preview.load_roi_from_various_sources("roi.geojson")
roi_polygon = preview.load_roi_from_various_sources(coordinate_list)
roi_polygon = preview.load_roi_from_various_sources(geojson_dict)

# Create map from file
preview_map = preview.create_interactive_map_from_file(results, "roi.geojson")
```

## Additional Functions

### Analysis Integration Functions

#### 1. `jupyter_quick_analysis(geojson_file, time_period, analysis_type)`
**Purpose**: Streamlined analysis for Jupyter workflows

```python
from planetscope_py import jupyter_quick_analysis

# Spatial analysis
spatial_result = jupyter_quick_analysis(
    "roi_selection.geojson", "2025-01-01/2025-01-31", "spatial"
)

# Temporal analysis
temporal_result = jupyter_quick_analysis(
    "roi_selection.geojson", "2025-01-01/2025-03-31", "temporal"
)

# Both analyses
both_results = jupyter_quick_analysis(
    "roi_selection.geojson", "2025-01-01/2025-03-31", "both"
)
```

### Utility Functions

#### 1. Quality Assessment Functions
```python
# Check scene metadata
for scene in results['features'][:5]:
    props = scene['properties']
    print(f"Scene: {props['id'][:12]}")
    print(f"  Cloud cover: {props.get('cloud_cover', 0)*100:.1f}%")
    print(f"  Sun elevation: {props.get('sun_elevation', 0):.1f}°")
    print(f"  Usable data: {props.get('usable_data', 0)*100:.1f}%")
```

#### 2. Cloud Cover Testing Function
```python
def test_cloud_filters(roi_polygon, time_period):
    """Test different cloud cover thresholds"""
    from planetscope_py import PlanetScopeQuery
    
    query = PlanetScopeQuery()
    thresholds = [0.0, 0.05, 0.1, 0.2]
    
    for threshold in thresholds:
        results = query.search_scenes(
            roi_polygon, time_period.split('/')[0], time_period.split('/')[1],
            cloud_cover_max=threshold
        )
        print(f"Cloud cover <={threshold*100:.0f}%: {len(results['features'])} scenes")
```

#### 3. Batch ROI Processing
```python
def batch_roi_analysis(roi_files, time_period, analysis_type="spatial"):
    """Process multiple ROI files"""
    results = []
    
    for roi_file in roi_files:
        try:
            result = jupyter_quick_analysis(roi_file, time_period, analysis_type)
            results.append({
                'file': roi_file,
                'scenes_found': result['scenes_found'],
                'success': True
            })
        except Exception as e:
            results.append({
                'file': roi_file,
                'error': str(e),
                'success': False
            })
    
    return results
```

## Integration Workflows

### Complete Jupyter Workflow

![Complete Workflow](https://raw.githubusercontent.com/Black-Lights/planetscope-py/main/docs/images/complete-workflow.svg)

```python
# Cell 1: Interactive ROI Selection
from planetscope_py import jupyter_roi_selector
roi_map = jupyter_roi_selector("milan")
roi_map

# Cell 2: Load ROI and Preview
from planetscope_py import jupyter_get_shapely_roi, quick_preview_with_shapely, PlanetScopeQuery

roi_polygon = jupyter_get_shapely_roi("roi_selection.geojson")
query = PlanetScopeQuery()

preview_map = quick_preview_with_shapely(
    query, roi_polygon, "2025-01-01/2025-01-31",
    max_scenes=15, cloud_cover_max=0.0
)
preview_map

# Cell 3: Analysis
from planetscope_py import jupyter_quick_analysis

result = jupyter_quick_analysis(
    "roi_selection.geojson", "2025-01-01/2025-01-31", "both"
)

print(f"Spatial: {result['spatial_analysis']['scenes_found']} scenes")
print(f"Temporal: {result['temporal_analysis']['scenes_found']} scenes")
```

### Quality-Focused Workflow

```python
# Step 1: ROI Selection
roi_polygon = jupyter_get_shapely_roi("roi_selection.geojson")

# Step 2: Test different cloud cover thresholds
test_cloud_filters(roi_polygon, "2025-01-01/2025-01-31")

# Step 3: Preview with strict quality filters
preview_map = quick_preview_with_shapely(
    query, roi_polygon, "2025-01-01/2025-01-31",
    max_scenes=10,
    cloud_cover_max=0.0,        # Zero clouds
    sun_elevation_min=45,       # High sun angle
    quality_category="standard"  # Standard quality
)

# Step 4: Analysis with same filters
result = analyze_roi_density(
    roi_polygon, "2025-01-01/2025-01-31",
    cloud_cover_max=0.0,
    sun_elevation_min=45
)
```

![Quality Filtering](https://raw.githubusercontent.com/Black-Lights/planetscope-py/main/docs/images/quality-filtering.svg)

## Troubleshooting

### Common Issues and Solutions

#### Import Errors
```python
# ImportError: cannot import name 'quick_preview_with_shapely'
# Solution: Use correct import
from planetscope_py import quick_preview_with_shapely  # Correct

# ImportError: Missing dependencies
# Solution: Install required packages
pip install folium shapely geopandas
```

#### Cloud Filtering Issues
```python
# Problem: Cloudy scenes still appear
# Solution: Use stricter filtering
preview_map = quick_preview_with_shapely(
    query, roi_polygon, "2025-01-01/2025-01-31",
    cloud_cover_max=0.0  # Zero cloud cover only
)
```

#### Map Display Issues
```python
# Problem: Map not showing in Jupyter
# Solution: Check Jupyter environment and dependencies
import sys
print(f"Python: {sys.executable}")

import folium
print(f"Folium version: {folium.__version__}")
```

### Performance Tips

1. **Limit scene count**: Use `max_scenes=10-20` for faster loading
2. **Strict cloud filtering**: Use `cloud_cover_max=0.0` for best quality
3. **Optimize ROI size**: Smaller ROIs load faster
4. **Use caching**: Save intermediate results

## Advanced Usage

### Custom Styling
```python
# Custom map styling
manager = InteractiveManager()
custom_map = manager.create_selection_map(
    zoom_start=8,
    tiles="CartoDB positron",
    width="800px",
    height="500px"
)
```

### Batch Processing
```python
# Process multiple ROI files
roi_files = ["milan.geojson", "rome.geojson", "london.geojson"]
results = batch_roi_analysis(roi_files, "last_month", "spatial")

for result in results:
    if result['success']:
        print(f"{result['file']}: {result['scenes_found']} scenes")
    else:
        print(f"{result['file']}: Error - {result['error']}")
```

### Integration with Analysis
```python
# Consistent quality filtering across workflow
quality_params = {
    'cloud_cover_max': 0.0,
    'sun_elevation_min': 40,
    'quality_category': 'standard'
}

# Preview with quality filters
preview_map = quick_preview_with_shapely(
    query, roi_polygon, "2025-01-01/2025-01-31", **quality_params
)

# Analysis with same filters
spatial_result = analyze_roi_density(
    roi_polygon, "2025-01-01/2025-01-31", **quality_params
)

temporal_result = analyze_roi_temporal_patterns(
    roi_polygon, "2025-01-01/2025-03-31", **quality_params
)
```

---

**PlanetScope-py Interactive & Preview Manager** - Making satellite imagery analysis simple and visual for everyone.