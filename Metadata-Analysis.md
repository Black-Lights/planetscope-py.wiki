
## MetadataProcessor Class

The `MetadataProcessor` class provides comprehensive analysis of Planet scene metadata, including quality assessment, coverage statistics, and intelligent recommendations for data selection.

## Basic Usage

### Initialize Processor

```python
from planetscope_py import MetadataProcessor

# Initialize with default configuration
processor = MetadataProcessor()

# Or with custom configuration
custom_config = {
    "quality_weight_cloud_cover": 0.5,
    "quality_weight_sun_elevation": 0.3
}
processor = MetadataProcessor(config=custom_config)
```

## Scene Metadata Extraction

### Extract Comprehensive Metadata

```python
# Assume you have a scene from search results
scene = results['features'][0]

# Extract all metadata
metadata = processor.extract_scene_metadata(scene)

print("Basic Information:")
print(f"Scene ID: {metadata['scene_id']}")
print(f"Acquisition Date: {metadata['acquisition_date']}")
print(f"Cloud Cover: {metadata['cloud_cover']:.1%}")
print(f"Sun Elevation: {metadata['sun_elevation']:.1f}°")

print("\nDerived Metrics:")
print(f"Season: {metadata['season']}")
print(f"Solar Conditions: {metadata['solar_conditions']}")
print(f"Suitability: {metadata['suitability']}")
print(f"Overall Quality: {metadata['overall_quality']:.2f}")
```

### Extracted Metadata Fields

#### Basic Scene Information
- `scene_id`: Unique scene identifier
- `item_type`: Planet item type (e.g., "PSScene")
- `satellite_id`: Satellite identifier
- `provider`: Data provider ("planet")
- `acquired`: Acquisition timestamp
- `published`: Publication timestamp

#### Acquisition Details
- `acquisition_date`: Date only (YYYY-MM-DD)
- `acquisition_time`: Time only (HH:MM:SS)
- `year`, `month`, `day_of_year`: Temporal components

#### Quality Metrics
- `cloud_cover`: Cloud coverage fraction (0.0-1.0)
- `sun_elevation`: Sun elevation angle (degrees)
- `sun_azimuth`: Sun azimuth angle (degrees)
- `usable_data`: Usable data fraction (when available)
- `ground_control`: Ground control availability

#### Geometric Properties
- `geometry_type`: Geometry type ("Polygon", "Point", etc.)
- `area_km2`: Scene area in square kilometers
- `bounds`: Bounding box coordinates
- `centroid`: Geographic center point
- `perimeter_km`: Perimeter length in kilometers
- `aspect_ratio`: Width/height ratio

#### Derived Metrics
- `season`: Seasonal classification ("winter", "spring", "summer", "autumn")
- `solar_conditions`: Solar quality ("optimal", "good", "marginal", "poor")
- `suitability`: Overall suitability ("excellent", "good", "fair", "poor")
- `overall_quality`: Composite quality score (0.0-1.0)

## Coverage Quality Assessment

### Analyze Scene Collections

```python
# Create a 100km x 100km polygon around Milan
milan_polygon = {
    "type": "Polygon",
    "coordinates": [[
        [8.55, 45.91],   # Northwest
        [9.83, 45.91],   # Northeast  
        [9.83, 45.02],   # Southeast
        [8.55, 45.02],   # Southwest
        [8.55, 45.91]    # Close polygon
    ]]
}

# Search for scenes over a region
results = query.search_scenes(
    geometry=milan_polygon,
    start_date="2024-06-01",
    end_date="2024-08-31",
    cloud_cover_max=0.20
)

# Comprehensive coverage assessment
assessment = processor.assess_coverage_quality(
    scenes=results["features"],
    target_geometry=milan_polygon
)

print(f"Total scenes: {assessment['total_scenes']}")
print("Quality Distribution:", assessment['quality_analysis']['suitability_distribution'])
print("Recommendations:", assessment['recommendations'])
```

### Assessment Results Structure

```python
assessment = {
    "total_scenes": 250,
    "coverage_statistics": {
        "total_area_km2": 15280.5,
        "unique_coverage_km2": 9893.67,
        "overlap_factor": 1.54,
        "coverage_efficiency": 0.85,
        "target_area_km2": 9893.67
    },
    "temporal_analysis": {
        "date_range": {
            "start": "2024-06-01",
            "end": "2024-08-31"
        },
        "span_days": 92,
        "total_scenes": 250,
        "monthly_distribution": {
            "2024-06": 85,
            "2024-07": 89,
            "2024-08": 76
        },
        "seasonal_distribution": {
            "summer": 250
        }
    },
    "quality_analysis": {
        "suitability_distribution": {
            "excellent": 180,
            "good": 58,
            "fair": 12,
            "poor": 0
        },
        "cloud_cover": {
            "mean": 0.025,
            "median": 0.0,
            "min": 0.0,
            "max": 0.2,
            "std": 0.047
        },
        "sun_elevation": {
            "mean": 50.4,
            "median": 51.3,
            "min": 46.2,
            "max": 55.1
        },
        "overall_quality": {
            "mean": 0.94,
            "median": 0.95,
            "min": 0.83,
            "max": 0.98
        }
    },
    "recommendations": [
        "Scene collection meets quality and coverage requirements.",
        "Excellent temporal coverage with consistent quality."
    ]
}
```

## Scene Filtering

### Filter by Metadata Criteria

```python
# Define filtering criteria
criteria = {
    "max_cloud_cover": 0.1,        # Maximum 10% cloud cover
    "min_sun_elevation": 40.0,     # Minimum 40° sun elevation
    "min_overall_quality": 0.8,    # Minimum quality score
    "quality_category": "standard" # Specific quality category
}

# Filter scenes and get statistics
filtered_scenes, stats = processor.filter_by_metadata_criteria(
    scenes=results['features'],
    criteria=criteria
)

print(f"Original scenes: {stats['original_count']}")
print(f"Filtered scenes: {stats['filtered_count']}")
print(f"Retention rate: {stats['retention_rate']:.1%}")
print("Rejection reasons:", dict(stats['rejection_reasons']))
```

### Filtering Statistics

```python
stats = {
    "original_count": 250,
    "filtered_count": 128,
    "retention_rate": 0.512,
    "rejection_reasons": {
        "cloud_cover_exceeded": 85,
        "sun_elevation_too_low": 42,
        "overall_quality_insufficient": 15
    }
}
```

## Quality Classification System

### Suitability Classification Logic

The system uses intelligent fallback logic for maximum compatibility:

#### Combined Logic (when both cloud_cover and usable_data available)
- **Excellent**: cloud_cover ≤ 0.1 AND usable_data ≥ 0.9
- **Good**: cloud_cover ≤ 0.2 AND usable_data ≥ 0.8  
- **Fair**: cloud_cover ≤ 0.4 AND usable_data ≥ 0.7
- **Poor**: All other combinations

#### Fallback Logic (when usable_data missing - Real Planet API scenario)
- **Excellent**: cloud_cover ≤ 0.05
- **Good**: cloud_cover ≤ 0.15
- **Fair**: cloud_cover ≤ 0.30
- **Poor**: cloud_cover > 0.30

### Quality Score Calculation

```python
# Quality scores are calculated for individual metrics
quality_scores = {
    "cloud_cover": 0.95,    # 1 - cloud_cover (higher = better)
    "sun_elevation": 0.85,  # sun_elevation / 60.0 (normalized)
    "usable_data": 0.92,    # Direct usable data fraction
    "ground_control": 1.0   # 1.0 if available, 0.8 if not
}

# Overall quality is weighted average
# Weights: cloud_cover=0.4, sun_elevation=0.2, usable_data=0.3, ground_control=0.1
overall_quality = 0.4*0.95 + 0.2*0.85 + 0.3*0.92 + 0.1*1.0 = 0.926
```

## Advanced Analysis

### Generate Metadata Summary

```python
# Comprehensive metadata summary for entire collection
summary = processor.generate_metadata_summary(results['features'])

print("Collection Overview:")
print(f"Total scenes: {summary['collection_overview']['total_scenes']}")
print(f"Unique satellites: {summary['collection_overview']['unique_satellites']}")
print(f"Date range: {summary['collection_overview']['date_range']}")

print("\nTemporal Analysis:")
print(f"Span: {summary['temporal_analysis']['span_days']} days")
print("Monthly distribution:", summary['temporal_analysis']['monthly_distribution'])

print("\nQuality Analysis:")
print("Suitability:", summary['quality_analysis']['suitability_distribution'])

print("\nSpatial Analysis:")
print(f"Total area: {summary['spatial_analysis']['area_km2']['total']:.1f} km²")
print("Extent:", summary['spatial_analysis']['extent'])
```

## Real-World Applications

### Example 1: Agricultural Season Analysis

```python
# Analyze crop monitoring scenes
crop_scenes = query.search_scenes(
    geometry=agricultural_area,
    start_date="2024-04-01",
    end_date="2024-10-31",
    cloud_cover_max=0.15
)

# Process metadata to understand seasonal coverage
assessment = processor.assess_coverage_quality(
    scenes=crop_scenes['features'],
    target_geometry=agricultural_area
)

# Extract seasonal patterns
seasonal = assessment['temporal_analysis']['seasonal_distribution']
print("Seasonal Coverage:")
print(f"Spring: {seasonal.get('spring', 0)} scenes")
print(f"Summer: {seasonal.get('summer', 0)} scenes") 
print(f"Autumn: {seasonal.get('autumn', 0)} scenes")

# Identify best quality scenes per month
monthly = assessment['temporal_analysis']['monthly_distribution']
for month, count in monthly.items():
    print(f"{month}: {count} scenes available")
```

### Example 2: Quality Threshold Analysis

```python
# Test different quality thresholds
quality_thresholds = [0.7, 0.8, 0.9, 0.95]

for threshold in quality_thresholds:
    filtered_scenes, stats = processor.filter_by_metadata_criteria(
        scenes=results['features'],
        criteria={"min_overall_quality": threshold}
    )
    
    print(f"Quality ≥ {threshold}: {stats['filtered_count']} scenes "
          f"({stats['retention_rate']:.1%} retention)")
```

### Example 3: Cloud Cover Impact Analysis

```python
# Analyze cloud cover distribution
cloud_cover_bands = [
    (0.0, 0.05, "Excellent"),
    (0.05, 0.15, "Good"), 
    (0.15, 0.30, "Fair"),
    (0.30, 1.0, "Poor")
]

for min_cc, max_cc, label in cloud_cover_bands:
    filtered_scenes, stats = processor.filter_by_metadata_criteria(
        scenes=results['features'],
        criteria={
            "max_cloud_cover": max_cc,
            "min_cloud_cover": min_cc  # Custom criterion
        }
    )
    
    print(f"{label} ({min_cc:.0%}-{max_cc:.0%} clouds): "
          f"{stats['filtered_count']} scenes")
```

## Error Handling

### Robust Metadata Processing

```python
from planetscope_py.exceptions import ValidationError

try:
    metadata = processor.extract_scene_metadata(scene)
except ValidationError as e:
    print(f"Invalid scene structure: {e.message}")
    print(f"Required fields: {e.details.get('required_fields', [])}")

# Handle scenes with missing fields gracefully
try:
    assessment = processor.assess_coverage_quality(
        scenes=incomplete_scenes,
        target_geometry=geometry
    )
except Exception as e:
    print(f"Assessment failed: {e}")
    # System provides safe defaults for missing data
```

## Performance Considerations

### Optimize Large Collections

```python
# For very large scene collections (1000+ scenes)
# Process in batches to manage memory
batch_size = 100
total_scenes = len(results['features'])

for i in range(0, total_scenes, batch_size):
    batch = results['features'][i:i+batch_size]
    
    batch_assessment = processor.assess_coverage_quality(
        scenes=batch,
        target_geometry=geometry
    )
    
    print(f"Processed batch {i//batch_size + 1}: "
          f"{batch_assessment['total_scenes']} scenes")
```

The Metadata Analysis system transforms raw Planet scene data into actionable intelligence for informed imagery selection and analysis workflows.