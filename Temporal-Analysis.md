# Temporal Analysis

> **Advanced temporal pattern analysis with 3D spatiotemporal data cubes**

The Temporal Analysis module provides comprehensive capabilities for analyzing acquisition patterns, detecting temporal gaps, and understanding seasonal trends in PlanetScope scene coverage.

## Overview

The `TemporalAnalyzer` creates 3D spatiotemporal data cubes with dimensions (latitude, longitude, time) that enable sophisticated temporal analysis including:

- **3D Data Cube Creation**: Multi-dimensional analysis structures
- **Seasonal Pattern Detection**: Automated identification of acquisition trends  
- **Temporal Gap Analysis**: Detection and severity assessment of coverage gaps
- **Acquisition Recommendations**: Data-driven suggestions for optimal planning
- **Time Series Analytics**: Comprehensive temporal statistics

## Quick Start

### Basic Temporal Analysis

```python
from planetscope_py import TemporalAnalyzer, TemporalConfig, TemporalResolution
from shapely.geometry import box

# Initialize temporal analyzer
config = TemporalConfig(
    temporal_resolution=TemporalResolution.WEEKLY,
    spatial_resolution=500.0,  # 500m spatial grid
    enable_gap_analysis=True
)

analyzer = TemporalAnalyzer(config)

# Create spatiotemporal data cube
roi = box(9.04, 45.40, 9.28, 45.52)  # Milan area
datacube = analyzer.create_spatiotemporal_datacube(
    scenes=results['features'],
    roi=roi,
    start_date="2024-01-01",
    end_date="2024-12-31"
)

# Analyze patterns
patterns = analyzer.analyze_acquisition_patterns(datacube)
print(f"Found {len(patterns['seasonal_patterns'])} seasonal patterns")
```

## Configuration

### TemporalConfig Options

```python
from planetscope_py import TemporalConfig, TemporalResolution

config = TemporalConfig(
    # Temporal resolution for analysis
    temporal_resolution=TemporalResolution.WEEKLY,  # DAILY, WEEKLY, MONTHLY
    
    # Spatial resolution in meters
    spatial_resolution=1000.0,  # Coarser for faster processing
    
    # Gap analysis settings
    enable_gap_analysis=True,
    gap_threshold_days=14,  # Consider gaps > 14 days significant
    
    # Quality filtering
    min_quality_score=0.6,  # Minimum scene quality to include
    
    # Processing options
    cache_results=True,
    verbose=True
)
```

### Temporal Resolution Options

| Resolution | Description | Use Case |
|------------|-------------|----------|
| `DAILY` | Daily time steps | High-frequency monitoring |
| `WEEKLY` | Weekly aggregation | Standard analysis |
| `MONTHLY` | Monthly aggregation | Long-term trends |

## Core Functions

### 1. Creating Spatiotemporal Data Cubes

```python
# Create data cube with all scenes
datacube = analyzer.create_spatiotemporal_datacube(
    scenes=scenes,
    roi=roi,
    temporal_resolution=TemporalResolution.WEEKLY
)

# Data cube structure
print(f"Dimensions: {datacube.dims}")
print(f"Variables: {list(datacube.data_vars)}")
print(f"Coordinates: {list(datacube.coords)}")

# Access scene count data
scene_counts = datacube['scene_count']  # 3D array: (time, lat, lon)
quality_scores = datacube['avg_quality']  # Average quality per cell
cloud_cover = datacube['avg_cloud_cover']  # Average cloud cover
```

### 2. Analyzing Acquisition Patterns

```python
# Comprehensive pattern analysis
analysis = analyzer.analyze_acquisition_patterns(datacube)

# Results structure
print("Analysis Results:")
print(f"- Frequency statistics: {analysis['frequency_stats']}")
print(f"- Seasonal patterns: {len(analysis['seasonal_patterns'])}")
print(f"- Summary statistics: {analysis['summary_statistics']}")

# Access specific patterns
for pattern in analysis['seasonal_patterns']:
    print(f"Season: {pattern.season.value}")
    print(f"Average scenes/week: {pattern.avg_scenes_per_week:.2f}")
    print(f"Coverage quality: {pattern.coverage_quality}")
    print(f"Recommended months: {pattern.recommended_months}")
```

### 3. Detecting Temporal Gaps

```python
# Detect coverage gaps
gaps = analyzer.detect_temporal_gaps(datacube)

print(f"Found {len(gaps)} temporal gaps")

for gap in gaps:
    print(f"Gap: {gap.start_date} to {gap.end_date}")
    print(f"Duration: {gap.duration_days} days ({gap.duration_weeks:.1f} weeks)")
    print(f"Severity: {gap.severity}")
    if gap.location:
        print(f"Location: {gap.location[0]:.3f}, {gap.location[1]:.3f}")
```

### 4. Generating Recommendations

```python
# Get optimization recommendations
recommendations = analyzer.generate_acquisition_recommendations(datacube)

print("Acquisition Recommendations:")
for rec in recommendations['temporal_optimization']:
    print(f"- {rec}")

for rec in recommendations['quality_improvements']:
    print(f"- {rec}")

for rec in recommendations['coverage_gaps']:
    print(f"- {rec}")
```

## Advanced Usage

### Custom Temporal Grids

```python
# High-resolution temporal analysis
config = TemporalConfig(
    temporal_resolution=TemporalResolution.DAILY,
    spatial_resolution=100.0,  # Fine spatial resolution
    enable_gap_analysis=True,
    gap_threshold_days=7  # Stricter gap detection
)

analyzer = TemporalAnalyzer(config)

# Create detailed data cube
datacube = analyzer.create_spatiotemporal_datacube(
    scenes=scenes,
    roi=roi,
    start_date=datetime(2024, 6, 1),
    end_date=datetime(2024, 8, 31)  # Summer period only
)
```

### Seasonal Analysis

```python
# Focus on specific seasonal patterns
seasonal_analysis = analyzer.analyze_seasonal_patterns(datacube)

for season, data in seasonal_analysis.items():
    print(f"\n{season} Analysis:")
    print(f"  Total scenes: {data['total_scenes']}")
    print(f"  Average scenes/week: {data['avg_scenes_per_week']:.2f}")
    print(f"  Coverage quality: {data['coverage_quality']}")
    print(f"  Peak month: {data['peak_month']}")
```

### Quality Trend Analysis

```python
# Analyze quality trends over time
quality_trends = analyzer.analyze_quality_trends(datacube)

print("Quality Trends:")
print(f"  Overall trend: {quality_trends['trend_direction']}")
print(f"  Average quality: {quality_trends['average_quality']:.3f}")
print(f"  Quality improvement: {quality_trends['quality_change']:.3f}")
print(f"  Best period: {quality_trends['best_period']}")
print(f"  Worst period: {quality_trends['worst_period']}")
```

## Data Structures

### TemporalGap

```python
@dataclass
class TemporalGap:
    start_date: datetime
    end_date: datetime
    duration_days: int
    location: Optional[Tuple[float, float]] = None  # lat, lon
    severity: str = "medium"  # low, medium, high, critical
    
    @property
    def duration_weeks(self) -> float:
        return self.duration_days / 7.0
```

### SeasonalPattern

```python
@dataclass
class SeasonalPattern:
    season: SeasonalPeriod  # SPRING, SUMMER, AUTUMN, WINTER
    avg_scenes_per_week: float
    peak_acquisition_month: str
    coverage_quality: str  # poor, fair, good, excellent
    recommended_months: List[str]
```

## Working with Data Cubes

### Accessing Data

```python
# Get data cube information
print(f"Time range: {datacube.time.min().values} to {datacube.time.max().values}")
print(f"Spatial extent: {datacube.lat.min().values} to {datacube.lat.max().values}")
print(f"                {datacube.lon.min().values} to {datacube.lon.max().values}")

# Extract time series for specific location
lat_point = 45.46  # Milan center
lon_point = 9.19

# Find nearest grid cell
lat_idx = abs(datacube.lat - lat_point).argmin()
lon_idx = abs(datacube.lon - lon_point).argmin()

# Extract time series
time_series = datacube['scene_count'][:, lat_idx, lon_idx]
print(f"Time series shape: {time_series.shape}")

# Calculate statistics
print(f"Mean scenes per period: {time_series.mean().values:.2f}")
print(f"Max scenes in period: {time_series.max().values}")
print(f"Periods with data: {(time_series > 0).sum().values}/{len(time_series)}")
```

### Aggregation Operations

```python
# Spatial aggregation - average over entire ROI
spatial_avg = datacube['scene_count'].mean(dim=['lat', 'lon'])
print(f"Average scenes per time period across ROI: {spatial_avg.values}")

# Temporal aggregation - total scenes per grid cell
temporal_sum = datacube['scene_count'].sum(dim='time')
print(f"Total scenes per grid cell: {temporal_sum.shape}")

# Seasonal aggregation
winter_months = [12, 1, 2]
winter_data = datacube.sel(time=datacube.time.dt.month.isin(winter_months))
winter_avg = winter_data['scene_count'].mean(dim='time')
```

## Performance Considerations

### Memory Management

```python
# For large areas, use coarser spatial resolution
config = TemporalConfig(
    temporal_resolution=TemporalResolution.WEEKLY,
    spatial_resolution=2000.0,  # 2km grid for large areas
    enable_gap_analysis=False  # Disable for faster processing
)

# Or process in chunks
def process_large_roi(scenes, large_roi):
    """Process large ROI in chunks."""
    # Split ROI into smaller chunks
    chunks = split_geometry(large_roi, chunk_size_km=50)
    
    results = []
    for chunk in chunks:
        chunk_datacube = analyzer.create_spatiotemporal_datacube(
            scenes=scenes,
            roi=chunk,
            temporal_resolution=TemporalResolution.MONTHLY
        )
        chunk_analysis = analyzer.analyze_acquisition_patterns(chunk_datacube)
        results.append(chunk_analysis)
    
    return merge_temporal_analysis_results(results)
```

### Caching Results

```python
# Enable caching for repeated analysis
config = TemporalConfig(
    cache_results=True,
    cache_dir="temporal_analysis_cache"
)

analyzer = TemporalAnalyzer(config)

# First run - creates cache
datacube = analyzer.create_spatiotemporal_datacube(scenes, roi)

# Second run - uses cache (much faster)
same_datacube = analyzer.create_spatiotemporal_datacube(scenes, roi)
```

## Error Handling

```python
from planetscope_py.exceptions import ValidationError, PlanetScopeError

try:
    datacube = analyzer.create_spatiotemporal_datacube(
        scenes=scenes,
        roi=roi
    )
    
    patterns = analyzer.analyze_acquisition_patterns(datacube)
    
except ValidationError as e:
    print(f"Validation error: {e}")
    # Handle invalid input data
    
except PlanetScopeError as e:
    print(f"Analysis error: {e}")
    # Handle analysis-specific errors
    
except ImportError as e:
    print(f"Missing dependency: {e}")
    # Handle missing xarray dependency
```

## Integration with Other Components

### With Spatial Analysis

```python
from planetscope_py import SpatialDensityEngine

# Combine spatial and temporal analysis
spatial_engine = SpatialDensityEngine()
spatial_result = spatial_engine.calculate_density(scenes, roi)

# Use temporal analysis to understand patterns
temporal_analyzer = TemporalAnalyzer()
datacube = temporal_analyzer.create_spatiotemporal_datacube(scenes, roi)
patterns = temporal_analyzer.analyze_acquisition_patterns(datacube)

# Combine insights
print(f"Spatial density range: {spatial_result.stats['min']}-{spatial_result.stats['max']}")
print(f"Temporal patterns: {len(patterns['seasonal_patterns'])} seasons identified")
```

### With Asset Management

```python
from planetscope_py import AssetManager

# Use temporal analysis to optimize downloads
gaps = analyzer.detect_temporal_gaps(datacube)

# Prioritize scenes that fill critical gaps
critical_gaps = [gap for gap in gaps if gap.severity == "critical"]

if critical_gaps:
    # Find scenes that would fill these gaps
    gap_filling_scenes = find_gap_filling_scenes(scenes, critical_gaps)
    
    # Download priority scenes
    asset_manager = AssetManager(query.auth)
    downloads = await asset_manager.activate_and_download_assets(gap_filling_scenes)
```

## Best Practices

### 1. Choose Appropriate Resolution

```python
# For overview analysis - use coarse resolution
overview_config = TemporalConfig(
    temporal_resolution=TemporalResolution.MONTHLY,
    spatial_resolution=5000.0  # 5km grid
)

# For detailed analysis - use fine resolution
detailed_config = TemporalConfig(
    temporal_resolution=TemporalResolution.WEEKLY,
    spatial_resolution=500.0  # 500m grid
)
```

### 2. Filter Quality Data

```python
# Include quality filtering in configuration
config = TemporalConfig(
    min_quality_score=0.7,  # Only high-quality scenes
    max_cloud_cover=0.2     # Low cloud cover only
)
```

### 3. Progressive Analysis

```python
# Start with overview, then drill down
def progressive_temporal_analysis(scenes, roi):
    # Step 1: Monthly overview
    overview = analyze_monthly_patterns(scenes, roi)
    
    # Step 2: Identify interesting periods
    interesting_periods = identify_high_activity_periods(overview)
    
    # Step 3: Detailed weekly analysis for interesting periods
    detailed_results = []
    for period in interesting_periods:
        weekly_analysis = analyze_weekly_patterns(scenes, roi, period)
        detailed_results.append(weekly_analysis)
    
    return overview, detailed_results
```

## Troubleshooting

### Common Issues

**1. Memory errors with large datasets**
```python
# Solution: Use coarser resolution or chunking
config = TemporalConfig(spatial_resolution=2000.0)  # Increase grid size
```

**2. Missing xarray dependency**
```python
# Solution: Install required dependency
pip install xarray>=2023.1.0
```

**3. Empty data cubes**
```python
# Check if scenes overlap with ROI
overlapping_scenes = [s for s in scenes if geometry_overlaps(s['geometry'], roi)]
print(f"Overlapping scenes: {len(overlapping_scenes)}/{len(scenes)}")
```

**4. Inconsistent temporal coverage**
```python
# Use gap detection to identify issues
gaps = analyzer.detect_temporal_gaps(datacube)
critical_gaps = [g for g in gaps if g.severity in ["high", "critical"]]
print(f"Critical gaps: {len(critical_gaps)}")
```

## Examples

See the [Temporal Analysis Examples](Temporal-Analysis-Examples) page for detailed workflow examples and use cases.