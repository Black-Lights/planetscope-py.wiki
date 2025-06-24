# GeoPackage Export

> **Professional GeoPackage creation with comprehensive metadata and imagery support**

The GeoPackage Export module provides professional capabilities for creating standardized GeoPackage files containing PlanetScope scene polygons, comprehensive metadata, and optionally downloaded imagery with proper spatial referencing.

## Overview

The `GeoPackageManager` creates professional GeoPackage files including:

- **Scene Footprint Polygons**: Vector layers with comprehensive metadata attributes
- **Multi-Layer Support**: Vector polygons and raster imagery in single file
- **Professional Schemas**: Minimal, standard, and comprehensive attribute schemas
- **GIS Software Integration**: Direct compatibility with QGIS, ArcGIS, and other tools
- **Automatic Styling**: Generation of .qml style files for immediate visualization
- **Cross-Platform Standards**: Standardized schemas for maximum compatibility

## Quick Start

### Basic GeoPackage Creation

```python
from planetscope_py import GeoPackageManager, GeoPackageConfig

# Initialize GeoPackage manager
geopackage_manager = GeoPackageManager()

# Create basic GeoPackage with scene polygons
layer_info = geopackage_manager.create_scene_geopackage(
    scenes=results['features'],
    output_path="milan_scenes.gpkg",
    roi=roi
)

print(f"Created GeoPackage: milan_scenes.gpkg")
print(f"Vector layer: {layer_info.feature_count} scene polygons")
print(f"Layer type: {layer_info.geometry_type}")
```

### GeoPackage with Downloaded Imagery

```python
# Configure for imagery inclusion
config = GeoPackageConfig(
    include_imagery=True,      # Include downloaded imagery
    clip_to_roi=True,         # Clip images to ROI
    attribute_schema="comprehensive"  # Full metadata attributes
)

geopackage_manager = GeoPackageManager(config=config)

# Create comprehensive GeoPackage
layer_info = geopackage_manager.create_scene_geopackage(
    scenes=results['features'],
    output_path="milan_analysis.gpkg",
    roi=roi,
    downloaded_files=downloaded_file_paths  # From AssetManager
)

print(f"Vector layer: {layer_info.feature_count} scene polygons")
print(f"Raster layers: Included downloaded imagery")
```

## Configuration Options

### GeoPackageConfig Settings

```python
from planetscope_py import GeoPackageConfig

# Comprehensive configuration
config = GeoPackageConfig(
    # Imagery options
    include_imagery=True,
    clip_to_roi=True,
    imagery_format="GeoTIFF",  # or "COG" (Cloud Optimized GeoTIFF)
    compression="LZW",         # LZW, DEFLATE, or JPEG
    overview_levels=[2, 4, 8, 16],  # Pyramid levels
    
    # Coordinate system
    target_crs="EPSG:4326",    # WGS84 (default)
    # target_crs="EPSG:3857",  # Web Mercator
    # target_crs="EPSG:32632", # UTM Zone 32N (for Italy)
    
    # Attribute schema
    attribute_schema="comprehensive",  # minimal, standard, comprehensive
    
    # File size limits
    max_raster_size_mb=100,    # Maximum raster size per layer
)
```

### Attribute Schema Options

| Schema | Description | Use Case |
|--------|-------------|----------|
| `minimal` | Basic attributes (ID, date, cloud cover) | Quick exports, small files |
| `standard` | Common metadata fields (~20 attributes) | General analysis workflows |
| `comprehensive` | All available metadata (~40+ attributes) | Detailed analysis, archival |

## Core Functions

### 1. Creating Scene GeoPackages

```python
# Basic scene GeoPackage
layer_info = geopackage_manager.create_scene_geopackage(
    scenes=scenes,
    output_path="scenes.gpkg",
    roi=roi,
    scene_name_field="id"  # Field to use for scene names
)

# Access layer information
print(f"Layer name: {layer_info.name}")
print(f"Feature count: {layer_info.feature_count}")
print(f"Geometry type: {layer_info.geometry_type}")
print(f"CRS: {layer_info.crs}")
print(f"Bounding box: {layer_info.bbox}")
print(f"Created: {layer_info.created}")
```

### 2. Adding Imagery to Existing GeoPackages

```python
# Add imagery to existing GeoPackage
success = geopackage_manager.add_imagery_to_existing_geopackage(
    geopackage_path="existing_scenes.gpkg",
    downloaded_files=new_downloaded_files,
    scene_mapping={"scene_001": "file_001.tif", "scene_002": "file_002.tif"}
)

if success:
    print("Successfully added imagery to existing GeoPackage")
```

### 3. GeoPackage Analysis and Information

```python
# Get comprehensive GeoPackage information
info = geopackage_manager.get_geopackage_info("analysis.gpkg")

print("GeoPackage Analysis:")
print(f"  File size: {info['file_size_mb']:.1f} MB")
print(f"  Total layers: {info['total_layers']}")
print(f"  Created: {info['created']}")

# Layer details
for layer_name, layer_info in info['layer_info'].items():
    print(f"\nLayer: {layer_name}")
    print(f"  Type: {layer_info['layer_type']}")
    print(f"  Features: {layer_info['feature_count']}")
    print(f"  Geometry: {layer_info['geometry_type']}")
    print(f"  CRS: {layer_info['crs']}")
```

## Attribute Schemas

### Minimal Schema
```python
minimal_attributes = [
    'scene_id',           # Scene identifier
    'acquired',           # Acquisition date
    'cloud_cover',        # Cloud cover percentage
    'area_km2'            # Scene area in km²
]
```

### Standard Schema
```python
standard_attributes = [
    # Basic information
    'scene_id', 'acquired', 'item_type',
    
    # Quality metrics
    'cloud_cover', 'sun_elevation', 'sun_azimuth',
    'quality_score', 'overall_quality',
    
    # Spatial information
    'area_km2', 'centroid_lat', 'centroid_lon',
    'roi_overlap_percent', 'roi_overlap_km2',
    
    # Technical details
    'pixel_resolution', 'instrument', 'satellite_id',
    'strip_id', 'published'
]
```

### Comprehensive Schema
```python
comprehensive_attributes = [
    # All standard attributes plus:
    'view_angle', 'gsd', 'epsg_code',
    'anomalous_pixels', 'ground_control',
    'provider', 'updated', 'columns', 'rows',
    'black_fill', 'visible_confidence_percent',
    'clear_confidence_percent', 'shadow_confidence_percent',
    'snow_ice_confidence_percent', 'heavy_haze_confidence_percent',
    'light_haze_confidence_percent', 'cloud_confidence_percent',
    # ... and more
]
```

## Working with GeoPackage Outputs

### Loading in QGIS

```python
# Automatic QGIS style generation
style_path = geopackage_manager.create_qgis_style(
    geopackage_path="analysis.gpkg",
    layer_name="scene_footprints"
)

print(f"QGIS style file created: {style_path}")

# Manual QGIS loading:
# 1. Open QGIS
# 2. Layer > Add Layer > Add Vector Layer
# 3. Select the .gpkg file
# 4. Choose the layer to load
# 5. Apply the .qml style file if generated
```

### Loading with GeoPandas

```python
import geopandas as gpd

# Load vector layer
scenes_gdf = gpd.read_file("analysis.gpkg", layer="scene_footprints")
print(f"Loaded {len(scenes_gdf)} scene polygons")

# Explore attributes
print("Available columns:")
for col in scenes_gdf.columns:
    if col != 'geometry':
        print(f"  {col}: {scenes_gdf[col].dtype}")

# Basic analysis
print(f"\nScene statistics:")
print(f"  Date range: {scenes_gdf['acquired'].min()} to {scenes_gdf['acquired'].max()}")
print(f"  Cloud cover: {scenes_gdf['cloud_cover'].mean():.1%} average")
print(f"  Quality score: {scenes_gdf['quality_score'].mean():.3f} average")
```

### Loading Raster Layers

```python
import rasterio

# List raster layers in GeoPackage
info = geopackage_manager.get_geopackage_info("analysis.gpkg")

raster_layers = [
    name for name, layer_info in info['layer_info'].items() 
    if layer_info['layer_type'] == 'raster'
]

print(f"Raster layers: {raster_layers}")

# Note: Direct raster access from GeoPackage may require specific tools
# Alternative: Access original files referenced in raster inventory layer
inventory_gdf = gpd.read_file("analysis.gpkg", layer="raster_inventory")
for idx, row in inventory_gdf.iterrows():
    print(f"Scene: {row['scene_id']}")
    print(f"File: {row['file_name']}")
    print(f"Size: {row['width']}x{row['height']} pixels")
    print(f"Bands: {row['band_count']}")
```

## Advanced Features

### Custom Metadata Processing

```python
from planetscope_py import MetadataProcessor

# Custom metadata processor for specific attributes
class CustomMetadataProcessor(MetadataProcessor):
    def extract_scene_metadata(self, scene):
        """Extract custom metadata fields."""
        base_metadata = super().extract_scene_metadata(scene)
        
        # Add custom fields
        props = scene.get('properties', {})
        base_metadata.update({
            'custom_quality_class': self._classify_quality(props),
            'acquisition_season': self._get_season(props.get('acquired')),
            'daynight_flag': self._classify_daynight(props),
            'processing_level': props.get('processing_level', 'unknown')
        })
        
        return base_metadata
    
    def _classify_quality(self, props):
        """Custom quality classification."""
        cloud_cover = props.get('cloud_cover', 1.0)
        sun_elevation = props.get('sun_elevation', 0)
        
        if cloud_cover < 0.05 and sun_elevation > 50:
            return 'premium'
        elif cloud_cover < 0.15 and sun_elevation > 30:
            return 'high'
        elif cloud_cover < 0.3:
            return 'medium'
        else:
            return 'low'

# Use custom processor
custom_processor = CustomMetadataProcessor()
geopackage_manager = GeoPackageManager(metadata_processor=custom_processor)
```

### Multi-ROI GeoPackages

```python
# Create GeoPackage with multiple regions
from shapely.geometry import box

# Define multiple ROIs
rois = {
    'milan_center': box(9.15, 45.45, 9.21, 45.50),
    'milan_north': box(9.10, 45.50, 9.25, 45.55),
    'milan_south': box(9.05, 45.40, 9.20, 45.45)
}

# Process each ROI separately
for roi_name, roi_geom in rois.items():
    # Filter scenes for this ROI
    roi_scenes = [
        scene for scene in scenes 
        if intersects_roi(scene['geometry'], roi_geom)
    ]
    
    if roi_scenes:
        layer_info = geopackage_manager.create_scene_geopackage(
            scenes=roi_scenes,
            output_path=f"analysis_{roi_name}.gpkg",
            roi=roi_geom
        )
        print(f"{roi_name}: {layer_info.feature_count} scenes")

# Alternative: Single GeoPackage with ROI identifier
def add_roi_identifier(scenes, rois):
    """Add ROI identifier to scene properties."""
    for scene in scenes:
        scene_geom = shape(scene['geometry'])
        
        for roi_name, roi_geom in rois.items():
            if scene_geom.intersects(roi_geom):
                scene['properties']['roi_name'] = roi_name
                break
    
    return scenes

# Add ROI identifiers and create single GeoPackage
scenes_with_roi = add_roi_identifier(scenes, rois)
layer_info = geopackage_manager.create_scene_geopackage(
    scenes=scenes_with_roi,
    output_path="multi_roi_analysis.gpkg"
)
```

### Temporal Grouping

```python
# Create GeoPackages grouped by time periods
from datetime import datetime, timedelta
from collections import defaultdict

def group_scenes_by_month(scenes):
    """Group scenes by acquisition month."""
    grouped = defaultdict(list)
    
    for scene in scenes:
        acquired = scene['properties']['acquired']
        date_obj = datetime.fromisoformat(acquired.replace('Z', '+00:00'))
        month_key = f"{date_obj.year}-{date_obj.month:02d}"
        grouped[month_key].append(scene)
    
    return dict(grouped)

# Create monthly GeoPackages
monthly_scenes = group_scenes_by_month(scenes)

for month, month_scenes in monthly_scenes.items():
    if len(month_scenes) >= 5:  # Only create if enough scenes
        output_path = f"scenes_{month}.gpkg"
        layer_info = geopackage_manager.create_scene_geopackage(
            scenes=month_scenes,
            output_path=output_path,
            roi=roi
        )
        print(f"{month}: {layer_info.feature_count} scenes -> {output_path}")
```

## Integration with Analysis Results

### Spatial Analysis Integration

```python
from planetscope_py import SpatialDensityEngine

# Perform spatial analysis
spatial_engine = SpatialDensityEngine()
density_result = spatial_engine.calculate_density(scenes, roi)

# Add density statistics to scene metadata
def enrich_with_density_stats(scenes, density_result):
    """Add spatial density statistics to scenes."""
    for scene in scenes:
        scene_geom = shape(scene['geometry'])
        
        # Calculate overlap with high-density areas
        high_density_overlap = calculate_density_overlap(
            scene_geom, density_result, threshold=5
        )
        
        scene['properties']['density_overlap_percent'] = high_density_overlap
        scene['properties']['density_method'] = density_result.method_used.value
        
    return scenes

# Create enriched GeoPackage
enriched_scenes = enrich_with_density_stats(scenes, density_result)
layer_info = geopackage_manager.create_scene_geopackage(
    scenes=enriched_scenes,
    output_path="enriched_analysis.gpkg",
    roi=roi
)
```

### Temporal Analysis Integration

```python
from planetscope_py import TemporalAnalyzer

# Perform temporal analysis
temporal_analyzer = TemporalAnalyzer()
datacube = temporal_analyzer.create_spatiotemporal_datacube(scenes, roi)
patterns = temporal_analyzer.analyze_acquisition_patterns(datacube)

# Add temporal analysis results to metadata
def enrich_with_temporal_stats(scenes, patterns):
    """Add temporal pattern statistics to scenes."""
    seasonal_patterns = {p.season.value: p for p in patterns['seasonal_patterns']}
    
    for scene in scenes:
        acquired = scene['properties']['acquired']
        date_obj = datetime.fromisoformat(acquired.replace('Z', '+00:00'))
        season = get_season_from_date(date_obj)
        
        if season in seasonal_patterns:
            pattern = seasonal_patterns[season]
            scene['properties']['seasonal_quality'] = pattern.coverage_quality
            scene['properties']['season_avg_scenes_week'] = pattern.avg_scenes_per_week
            scene['properties']['acquisition_season'] = season
    
    return scenes

# Create temporally enriched GeoPackage
enriched_scenes = enrich_with_temporal_stats(scenes, patterns)
layer_info = geopackage_manager.create_scene_geopackage(
    scenes=enriched_scenes,
    output_path="temporal_enriched.gpkg",
    roi=roi
)
```

## Quality Assurance and Validation

### GeoPackage Validation

```python
# Validate GeoPackage integrity
def validate_geopackage(geopackage_path):
    """Comprehensive GeoPackage validation."""
    validation_results = {
        'file_exists': False,
        'readable': False,
        'has_vector_layers': False,
        'has_raster_layers': False,
        'crs_valid': False,
        'geometry_valid': False,
        'attributes_complete': False
    }
    
    try:
        # Check file existence
        gp_path = Path(geopackage_path)
        validation_results['file_exists'] = gp_path.exists()
        
        if not validation_results['file_exists']:
            return validation_results
        
        # Check readability
        try:
            info = geopackage_manager.get_geopackage_info(geopackage_path)
            validation_results['readable'] = True
            
            # Check layers
            layer_types = [
                layer_info['layer_type'] 
                for layer_info in info['layer_info'].values()
            ]
            validation_results['has_vector_layers'] = 'vector' in layer_types
            validation_results['has_raster_layers'] = 'raster' in layer_types
            
        except Exception as e:
            print(f"Readability check failed: {e}")
            return validation_results
        
        # Detailed vector layer validation
        if validation_results['has_vector_layers']:
            gdf = gpd.read_file(geopackage_path)
            
            # CRS validation
            validation_results['crs_valid'] = gdf.crs is not None
            
            # Geometry validation
            valid_geometries = gdf.geometry.is_valid.all()
            validation_results['geometry_valid'] = valid_geometries
            
            # Attribute completeness
            required_columns = ['scene_id', 'acquired', 'cloud_cover']
            has_required = all(col in gdf.columns for col in required_columns)
            validation_results['attributes_complete'] = has_required
        
        return validation_results
        
    except Exception as e:
        print(f"Validation error: {e}")
        return validation_results

# Validate created GeoPackage
validation = validate_geopackage("analysis.gpkg")
print("Validation Results:")
for check, passed in validation.items():
    status = "✅" if passed else "❌"
    print(f"  {check}: {status}")
```

### Data Integrity Checks

```python
# Check data integrity and completeness
def check_data_integrity(geopackage_path, original_scenes):
    """Check data integrity against original scenes."""
    # Load GeoPackage
    gdf = gpd.read_file(geopackage_path)
    
    print("Data Integrity Check:")
    print(f"  Original scenes: {len(original_scenes)}")
    print(f"  GeoPackage features: {len(gdf)}")
    
    # Check for missing scenes
    original_ids = {scene['properties']['id'] for scene in original_scenes}
    geopackage_ids = set(gdf['scene_id'])
    
    missing_ids = original_ids - geopackage_ids
    extra_ids = geopackage_ids - original_ids
    
    if missing_ids:
        print(f"  ⚠️  Missing scenes: {len(missing_ids)}")
        for scene_id in list(missing_ids)[:5]:  # Show first 5
            print(f"    - {scene_id}")
    
    if extra_ids:
        print(f"  ⚠️  Extra scenes: {len(extra_ids)}")
    
    # Check attribute completeness
    null_counts = gdf.isnull().sum()
    problematic_columns = null_counts[null_counts > 0]
    
    if len(problematic_columns) > 0:
        print(f"  ⚠️  Columns with null values:")
        for col, count in problematic_columns.items():
            print(f"    {col}: {count} nulls")
    else:
        print(f"  ✅ No missing attribute values")
    
    # Check geometry validity
    invalid_geoms = (~gdf.geometry.is_valid).sum()
    if invalid_geoms > 0:
        print(f"  ⚠️  Invalid geometries: {invalid_geoms}")
    else:
        print(f"  ✅ All geometries valid")

# Run integrity check
check_data_integrity("analysis.gpkg", original_scenes)
```

## Export and Reporting

### Generate GeoPackage Reports

```python
# Generate comprehensive analysis report
report_path = geopackage_manager.export_geopackage_report(
    geopackage_path="analysis.gpkg",
    output_path="analysis_report.json"
)

# Load and display report
import json
with open(report_path, 'r') as f:
    report = json.load(f)

print("GeoPackage Analysis Report:")
print(f"  Generated: {report['generated_at']}")
print(f"  Total layers: {report['geopackage_analysis']['total_layers']}")
print(f"  File size: {report['geopackage_analysis']['file_size_mb']:.1f} MB")

if 'processed_rasters' in report:
    print(f"  Raster files: {len(report['processed_rasters'])}")
    total_raster_size = sum(r['file_size_mb'] for r in report['processed_rasters'])
    print(f"  Total raster size: {total_raster_size:.1f} MB")
```

### Export to Other Formats

```python
# Convert GeoPackage to other formats
def export_to_multiple_formats(geopackage_path, output_dir):
    """Export GeoPackage to multiple GIS formats."""
    output_path = Path(output_dir)
    output_path.mkdir(exist_ok=True)
    
    # Load data
    gdf = gpd.read_file(geopackage_path)
    
    # Export to Shapefile
    shapefile_path = output_path / "scenes.shp"
    gdf.to_file(shapefile_path, driver='ESRI Shapefile')
    print(f"Exported to Shapefile: {shapefile_path}")
    
    # Export to GeoJSON
    geojson_path = output_path / "scenes.geojson"
    gdf.to_file(geojson_path, driver='GeoJSON')
    print(f"Exported to GeoJSON: {geojson_path}")
    
    # Export to CSV (without geometry)
    csv_path = output_path / "scene_metadata.csv"
    metadata_df = gdf.drop('geometry', axis=1)
    metadata_df.to_csv(csv_path, index=False)
    print(f"Exported metadata to CSV: {csv_path}")
    
    # Export to KML for Google Earth
    kml_path = output_path / "scenes.kml"
    gdf.to_file(kml_path, driver='KML')
    print(f"Exported to KML: {kml_path}")

# Convert to multiple formats
export_to_multiple_formats("analysis.gpkg", "exported_formats")
```

## Performance Optimization

### Large Dataset Handling

```python
# Optimize for large datasets
def create_large_dataset_geopackage(scenes, output_path, chunk_size=1000):
    """Create GeoPackage for large scene datasets using chunking."""
    
    # Process in chunks to manage memory
    total_scenes = len(scenes)
    processed = 0
    
    for i in range(0, total_scenes, chunk_size):
        chunk = scenes[i:i + chunk_size]
        
        if i == 0:
            # Create initial GeoPackage
            layer_info = geopackage_manager.create_scene_geopackage(
                scenes=chunk,
                output_path=output_path,
                roi=roi
            )
        else:
            # Append to existing GeoPackage
            append_scenes_to_geopackage(chunk, output_path)
        
        processed += len(chunk)
        print(f"Processed {processed}/{total_scenes} scenes ({processed/total_scenes:.1%})")
    
    return output_path

# Create optimized GeoPackage for large datasets
if len(scenes) > 5000:  # For large datasets
    large_geopackage = create_large_dataset_geopackage(
        scenes=scenes,
        output_path="large_analysis.gpkg",
        chunk_size=1000
    )
```

### Memory Management

```python
# Memory-efficient configuration
memory_config = GeoPackageConfig(
    include_imagery=False,  # Disable imagery for memory efficiency
    attribute_schema="minimal",  # Use minimal schema
    compression="DEFLATE",  # Better compression
    max_raster_size_mb=50   # Smaller raster size limit
)

memory_manager = GeoPackageManager(config=memory_config)

# Process with memory monitoring
import psutil
import gc

def monitor_memory_usage():
    """Monitor current memory usage."""
    process = psutil.Process()
    memory_mb = process.memory_info().rss / 1024 / 1024
    return memory_mb

print(f"Initial memory: {monitor_memory_usage():.1f} MB")

# Create GeoPackage with memory monitoring
layer_info = memory_manager.create_scene_geopackage(
    scenes=scenes,
    output_path="memory_efficient.gpkg",
    roi=roi
)

print(f"Final memory: {monitor_memory_usage():.1f} MB")

# Force garbage collection
gc.collect()
```

## Error Handling and Troubleshooting

### Common Issues and Solutions

```python
from planetscope_py.exceptions import ValidationError, PlanetScopeError

# Comprehensive error handling
def robust_geopackage_creation(scenes, output_path, roi=None):
    """Create GeoPackage with comprehensive error handling."""
    try:
        # Validate inputs
        if not scenes:
            raise ValidationError("No scenes provided for GeoPackage creation")
        
        if len(scenes) > 10000:
            print("⚠️  Large dataset detected - using memory-efficient processing")
            config = GeoPackageConfig(attribute_schema="minimal")
            manager = GeoPackageManager(config=config)
        else:
            manager = geopackage_manager
        
        # Create GeoPackage
        layer_info = manager.create_scene_geopackage(
            scenes=scenes,
            output_path=output_path,
            roi=roi
        )
        
        # Validate result
        if not Path(output_path).exists():
            raise PlanetScopeError(f"GeoPackage creation failed - file not created")
        
        # Check file size
        file_size_mb = Path(output_path).stat().st_size / (1024 * 1024)
        if file_size_mb < 0.01:  # Less than 10KB
            raise PlanetScopeError("GeoPackage appears to be empty or corrupted")
        
        print(f"✅ Successfully created GeoPackage: {output_path}")
        print(f"   Features: {layer_info.feature_count}")
        print(f"   File size: {file_size_mb:.1f} MB")
        
        return layer_info
        
    except ValidationError as e:
        print(f"❌ Validation error: {e}")
        return None
        
    except PlanetScopeError as e:
        print(f"❌ GeoPackage creation error: {e}")
        return None
        
    except Exception as e:
        print(f"❌ Unexpected error: {e}")
        # Cleanup partial files
        if Path(output_path).exists():
            Path(output_path).unlink()
        return None

# Use robust creation
result = robust_geopackage_creation(scenes, "robust_analysis.gpkg", roi)
```

### Debugging and Diagnostics

```python
# Enable detailed logging for debugging
import logging

logging.basicConfig(level=logging.DEBUG)
logger = logging.getLogger('planetscope_py.geopackage_manager')

# Create GeoPackage with detailed logging
layer_info = geopackage_manager.create_scene_geopackage(
    scenes=scenes[:5],  # Small test dataset
    output_path="debug_test.gpkg",
    roi=roi
)

# Diagnostic information
print("Diagnostic Information:")
print(f"  Schema used: {geopackage_manager.config.attribute_schema}")
print(f"  CRS: {geopackage_manager.config.target_crs}")
print(f"  Imagery included: {geopackage_manager.config.include_imagery}")
print(f"  Processed rasters: {len(geopackage_manager.processed_rasters)}")
```

## Best Practices

### 1. Choose Appropriate Schema

```python
# Schema selection guidelines

# For quick analysis and small files
quick_config = GeoPackageConfig(attribute_schema="minimal")

# For standard GIS workflows
standard_config = GeoPackageConfig(attribute_schema="standard")

# For comprehensive analysis and archival
comprehensive_config = GeoPackageConfig(attribute_schema="comprehensive")
```

### 2. Optimize File Organization

```python
# Organized file structure
def create_organized_outputs(scenes, base_dir="analysis_outputs"):
    """Create organized GeoPackage outputs."""
    base_path = Path(base_dir)
    base_path.mkdir(exist_ok=True)
    
    # Vector data
    vector_path = base_path / "vector"
    vector_path.mkdir(exist_ok=True)
    
    # Create scene polygons
    scenes_geopackage = vector_path / "scene_footprints.gpkg"
    layer_info = geopackage_manager.create_scene_geopackage(
        scenes=scenes,
        output_path=scenes_geopackage,
        roi=roi
    )
    
    # Raster data (if available)
    if downloaded_files:
        raster_path = base_path / "raster"
        raster_path.mkdir(exist_ok=True)
        
        # GeoPackage with imagery
        imagery_geopackage = raster_path / "scenes_with_imagery.gpkg"
        imagery_config = GeoPackageConfig(include_imagery=True)
        imagery_manager = GeoPackageManager(config=imagery_config)
        
        imagery_layer_info = imagery_manager.create_scene_geopackage(
            scenes=scenes,
            output_path=imagery_geopackage,
            roi=roi,
            downloaded_files=downloaded_files
        )
    
    # Metadata exports
    metadata_path = base_path / "metadata"
    metadata_path.mkdir(exist_ok=True)
    
    # Export metadata to CSV
    gdf = gpd.read_file(scenes_geopackage)
    metadata_df = gdf.drop('geometry', axis=1)
    metadata_df.to_csv(metadata_path / "scene_metadata.csv", index=False)
    
    return {
        'vector_geopackage': scenes_geopackage,
        'imagery_geopackage': imagery_geopackage if downloaded_files else None,
        'metadata_csv': metadata_path / "scene_metadata.csv"
    }

# Create organized outputs
outputs = create_organized_outputs(scenes)
```

### 3. Version Control and Documentation

```python
# Add version and processing information
def add_processing_metadata(geopackage_path, processing_info):
    """Add processing metadata to GeoPackage."""
    
    # Create processing information table
    processing_df = pd.DataFrame([{
        'processing_date': datetime.now().isoformat(),
        'library_version': planetscope_py.__version__,
        'scene_count': processing_info['scene_count'],
        'roi_area_km2': processing_info['roi_area_km2'],
        'date_range_start': processing_info['date_range'][0],
        'date_range_end': processing_info['date_range'][1],
        'processing_parameters': json.dumps(processing_info['parameters'])
    }])
    
    # Add as non-spatial table
    processing_df.to_sql(
        name='processing_metadata',
        con=sqlite3.connect(geopackage_path),
        if_exists='replace',
        index=False
    )

# Add processing metadata
processing_info = {
    'scene_count': len(scenes),
    'roi_area_km2': calculate_area_km2(roi),
    'date_range': ('2024-01-01', '2024-12-31'),
    'parameters': {
        'cloud_cover_max': 0.3,
        'attribute_schema': 'comprehensive'
    }
}

add_processing_metadata("analysis.gpkg", processing_info)
```

## Examples and Use Cases

### Complete Workflow Example

```python
async def complete_geopackage_workflow():
    """Complete workflow: search, analyze, download, and export."""
    
    # 1. Scene discovery
    query = PlanetScopeQuery()
    results = query.search_scenes(
        geometry=roi,
        start_date="2024-01-01",
        end_date="2024-06-30",
        cloud_cover_max=0.2
    )
    
    # 2. Spatial analysis
    spatial_engine = SpatialDensityEngine()
    spatial_result = spatial_engine.calculate_density(results['features'], roi)
    
    # 3. Temporal analysis
    temporal_analyzer = TemporalAnalyzer()
    datacube = temporal_analyzer.create_spatiotemporal_datacube(results['features'], roi)
    
    # 4. Asset management
    asset_manager = AssetManager(query.auth)
    downloads = await asset_manager.activate_and_download_assets(
        scenes=results['features'][:20],
        clip_to_roi=roi
    )
    
    # 5. Create comprehensive GeoPackage
    config = GeoPackageConfig(
        include_imagery=True,
        attribute_schema="comprehensive",
        clip_to_roi=True
    )
    
    geopackage_manager = GeoPackageManager(config=config)
    
    # Get downloaded file paths
    downloaded_files = [
        d.downloaded_file_path for d in downloads 
        if d.status == AssetStatus.COMPLETED
    ]
    
    # Create final GeoPackage
    layer_info = geopackage_manager.create_scene_geopackage(
        scenes=results['features'],
        output_path="complete_analysis.gpkg",
        roi=roi,
        downloaded_files=downloaded_files
    )
    
    # Generate report
    report_path = geopackage_manager.export_geopackage_report(
        "complete_analysis.gpkg",
        "analysis_report.json"
    )
    
    return {
        'geopackage_path': "complete_analysis.gpkg",
        'layer_info': layer_info,
        'report_path': report_path,
        'downloaded_assets': len(downloaded_files)
    }

# Run complete workflow
# workflow_result = await complete_geopackage_workflow()
```

See the [GeoPackage Export Examples](GeoPackage-Export-Examples) page for detailed workflow examples and use cases.