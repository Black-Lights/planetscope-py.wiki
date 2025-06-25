# PlanetScope-py

> **Professional Python library for PlanetScope satellite imagery analysis**

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![Library Complete](https://img.shields.io/badge/Library%20Status-Complete-green.svg)](#current-status)
[![Test Coverage](https://img.shields.io/badge/coverage-100%25-brightgreen.svg)](#testing)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Project Overview

PlanetScope-py is a comprehensive Python library designed for remote sensing researchers, GIS analysts, and Earth observation professionals who need reliable tools for working with PlanetScope satellite imagery. The library provides a complete foundation for satellite imagery workflows, from scene discovery to advanced spatial-temporal density analysis, asset management, and professional data export.

## Current Status

**Library Status**: Complete with Advanced Features  
**Test Coverage**: 349/349 tests passing (100%)  
**Real Planet API**: Fully integrated and tested  
**Spatial Analysis**: Three computational methods implemented  
**Temporal Analysis**: Complete grid-based temporal pattern analysis with FAST/ACCURATE optimization  
**Asset Management**: Quota monitoring and download management  
**Data Export**: Professional GeoPackage creation with imagery support  
**ROI Input Support**: Shapefiles, GeoJSON, WKT, and coordinate lists  
**Python Support**: 3.10+  
**License**: MIT  

## Key Features

### Scene Discovery System
- **Advanced Search**: Spatiotemporal filtering with cloud cover, sun elevation, and quality thresholds
- **Multi-geometry Support**: Points, polygons, and complex geometries with automatic validation
- **Flexible ROI Input**: Support for shapefiles (.shp), GeoJSON files (.geojson), WKT strings, and coordinate lists
- **Batch Operations**: Process multiple regions simultaneously with intelligent rate limiting
- **Smart Filtering**: Quality-based scene selection with comprehensive metadata analysis

### Metadata Processing Engine
- **Comprehensive Analysis**: Extract 40+ metadata fields per scene including derived metrics
- **Quality Assessment**: Automated suitability classification (Excellent/Good/Fair/Poor)
- **Coverage Statistics**: Spatial overlap, temporal distribution, and gap analysis
- **Smart Recommendations**: Actionable insights for optimal data selection

### Spatial Analysis Engine
- **Multi-Algorithm Density Calculation**: Three computational methods for different use cases
- **High-Resolution Analysis**: Support for 3m to 1000m grid resolutions
- **Performance Optimization**: Automatic method selection based on dataset characteristics
- **Memory Efficient Processing**: Adaptive grid and chunking for large areas
- **Professional Visualization**: GeoTIFF export with QGIS styling

### Temporal Analysis Engine (NEW)
- **Grid-Based Temporal Pattern Analysis**: Complete temporal analysis using the same coordinate-corrected grid approach as spatial density
- **Multiple Temporal Metrics**: Coverage days, mean/median intervals, temporal density, and coverage frequency
- **Performance Optimization**: FAST and ACCURATE methods with automatic selection based on grid size
- **Professional Outputs**: GeoTIFF files with QML styling, comprehensive summary plots, and JSON metadata
- **ROI Integration**: Same flexible ROI input support as other modules (shapefiles, GeoJSON, etc.)
- **Time Series Analytics**: Comprehensive temporal statistics and gap analysis for acquisition planning

### Asset Management System
- **Intelligent Quota Monitoring**: Real-time tracking of Planet subscription usage across multiple APIs
- **Asset Activation & Download**: Automated asset processing with progress tracking
- **Download Management**: Parallel downloads with retry logic and error recovery
- **User Confirmation System**: Interactive prompts for download decisions with impact calculation
- **ROI Clipping Support**: Automatic scene clipping to regions of interest during download

### Professional Data Export
- **GeoPackage Creation**: Comprehensive GeoPackage files with scene polygons and metadata
- **Multi-Layer Support**: Vector polygons and raster imagery in standardized format
- **GIS Software Integration**: Direct compatibility with QGIS, ArcGIS, and other professional tools
- **Flexible Schemas**: Support for minimal, standard, and comprehensive attribute schemas
- **QGIS Styling**: Automatic generation of .qml style files for immediate visualization

### Robust Infrastructure
- **Authentication System**: Hierarchical API key detection with secure credential management
- **Configuration Management**: Multi-source configuration with environment variable support
- **Input Validation**: Comprehensive geometry, date, and parameter validation with file path support
- **Exception Handling**: Professional error hierarchy with detailed context and troubleshooting guidance
- **Cross-Platform**: Full compatibility with Windows, macOS, and Linux environments

## Architecture

```
PlanetScope-py Architecture
├── Core Infrastructure
│   ├── Authentication & Security
│   ├── Configuration Management
│   ├── Input Validation & Utilities (Enhanced with file support)
│   └── Exception Handling
├── Planet API Integration
│   ├── Scene Discovery (PlanetScopeQuery)
│   ├── Metadata Processing (MetadataProcessor)
│   └── Rate Limiting & Performance
├── Spatial Analysis Engine
│   ├── Density Calculation (SpatialDensityEngine)
│   ├── Adaptive Grid Processing
│   ├── Performance Optimization
│   └── Visualization & Export
├── Temporal Analysis Engine (NEW)
│   ├── Grid-Based Pattern Analysis (TemporalAnalyzer)
│   ├── Temporal Metrics Calculation
│   ├── Performance Optimization (FAST/ACCURATE)
│   └── Professional Visualization & Export
├── Asset Management System
│   ├── Quota Monitoring (AssetManager)
│   ├── Download Management
│   ├── Progress Tracking
│   └── User Interaction
└── Data Export System
    ├── GeoPackage Creation (GeoPackageManager)
    ├── Multi-format Support
    ├── Professional Schemas
    └── GIS Integration
```

## Use Cases

### Use Case 1: Scene Discovery & Quality Assessment
**Perfect for**: Data acquisition workflows, operational monitoring
- Automated scene discovery through Planet API integration
- Advanced quality filtering with custom criteria
- Comprehensive metadata analysis and quality scoring
- Flexible output options for downstream analysis workflows
- **Enhanced ROI Support**: Use existing shapefiles and GeoJSON files directly

### Use Case 2: Spatial and Temporal Density Analysis (ENHANCED)
**Perfect for**: Research applications, monitoring programs, acquisition planning
- **Spatial density calculations** using multiple optimized algorithms (rasterization, vector overlay, adaptive grid)
- **High-resolution analysis** from 3m to 1000m grid resolutions
- **NEW: Complete temporal pattern analysis** with grid-based approach and coordinate system fixes
- **NEW: Performance optimization** with FAST (vectorized) and ACCURATE (cell-by-cell) methods
- **Coverage gap identification** and optimization recommendations
- **Professional visualization** with GeoTIFF export and QGIS integration
- **Flexible ROI input** supporting shapefiles, GeoJSON files, WKT strings, and coordinate lists

### Use Case 3: Asset Management & Download
**Perfect for**: Operational workflows, data acquisition management
- **Intelligent quota monitoring** with real-time usage tracking
- **Asset activation and download** with progress monitoring
- **ROI-based clipping** for efficient data management
- **User confirmation workflows** with impact assessment
- **Parallel download management** with retry logic

### Use Case 4: Professional Data Export
**Perfect for**: GIS workflows, project documentation, data sharing
- **Comprehensive GeoPackage creation** with scene polygons and imagery
- **Multi-layer support** with standardized schemas
- **Professional metadata** with quality scores and analysis metrics
- **GIS software integration** with automatic styling
- **Cross-platform compatibility** for diverse workflows

## Quick Start

### Basic Scene Search with File-Based ROI
```python
from planetscope_py import PlanetScopeQuery

# Initialize query system (automatically detects API key)
query = PlanetScopeQuery()

# NEW: Use shapefile directly as ROI
results = query.search_scenes(
    geometry=r'C:\path\to\study_area.shp',  # Direct file path support
    start_date="2025-01-01",
    end_date="2025-01-31",
    cloud_cover_max=0.2,  # 20% maximum cloud cover
    item_types=["PSScene"]
)

print(f"Found {len(results['features'])} scenes")
```

### Temporal Analysis with File-Based ROI (NEW)
```python
from planetscope_py import analyze_roi_temporal_patterns

# NEW: Complete temporal analysis with shapefile input
result = analyze_roi_temporal_patterns(
    r'C:\path\to\milan_roi.shp',  # Shapefile input
    "2025-01-01/2025-03-31",
    spatial_resolution=500,
    optimization_level="fast",  # Use FAST vectorized method
    clip_to_roi=True,
    cloud_cover_max=0.3,
    create_visualizations=True  # Creates comprehensive 4-panel summary
)

print(f"Found {result['scenes_found']} scenes")
print(f"Mean coverage days: {result['temporal_result'].temporal_stats['mean_coverage_days']:.1f}")
print(f"Computation time: {result['temporal_result'].computation_time:.1f} seconds")
print(f"Output directory: {result['output_directory']}")
```

### Flexible ROI Input Examples (NEW)
```python
from planetscope_py import analyze_roi_temporal_patterns

# 1. Shapefile input
result = analyze_roi_temporal_patterns(
    r'C:\GIS\study_areas\amazon_roi.shp',
    "2025-01-01/2025-06-30"
)

# 2. GeoJSON file input
result = analyze_roi_temporal_patterns(
    r'C:\GIS\boundaries\urban_area.geojson',
    "2025-01-01/2025-03-31"
)

# 3. WKT string input
wkt_roi = "POLYGON((9.1 45.45, 9.25 45.45, 9.25 45.5, 9.1 45.5, 9.1 45.45))"
result = analyze_roi_temporal_patterns(wkt_roi, "2025-01-01/2025-01-31")

# 4. Shapely object (existing support)
from shapely.geometry import box
bbox_roi = box(9.04, 45.40, 9.28, 45.52)  # Milan bounding box
result = analyze_roi_temporal_patterns(bbox_roi, "2025-01-01/2025-01-31")

# 5. GeoJSON dictionary (existing support)
geojson_roi = {
    "type": "Polygon",
    "coordinates": [[[9.1, 45.45], [9.25, 45.45], [9.25, 45.5], [9.1, 45.5], [9.1, 45.45]]]
}
result = analyze_roi_temporal_patterns(geojson_roi, "2025-01-01/2025-01-31")
```

### Complete Analysis Workflow with Enhanced Features
```python
from planetscope_py import (
    PlanetScopeQuery, SpatialDensityEngine, TemporalAnalyzer,
    AssetManager, GeoPackageManager, analyze_roi_temporal_patterns
)

async def complete_analysis_workflow():
    # 1. Scene discovery with shapefile ROI
    query = PlanetScopeQuery()
    roi_shapefile = r'C:\GIS\study_areas\milan_area.shp'  # Use existing shapefile
    
    results = query.search_scenes(
        geometry=roi_shapefile,  # Direct shapefile support
        start_date="2024-01-01",
        end_date="2024-12-31",
        cloud_cover_max=0.3
    )
    
    # 2. Spatial analysis
    spatial_engine = SpatialDensityEngine()
    spatial_result = spatial_engine.calculate_density(results['features'], roi_shapefile)
    
    # 3. NEW: Complete temporal analysis with performance optimization
    temporal_result = analyze_roi_temporal_patterns(
        roi_shapefile,  # Same shapefile for consistency
        "2024-01-01/2024-12-31",
        spatial_resolution=100,
        optimization_level="auto",  # Automatic FAST/ACCURATE selection
        clip_to_roi=True,
        create_visualizations=True,
        export_geotiffs=True
    )
    
    # 4. Asset management (with user confirmation)
    asset_manager = AssetManager(query.auth)
    quota_info = await asset_manager.get_quota_info()
    
    if quota_info.remaining_area_km2 > 100:  # Check available quota
        downloads = await asset_manager.activate_and_download_assets(
            scenes=results['features'][:20],  # Download subset
            clip_to_roi=roi_shapefile  # ROI clipping with file support
        )
    else:
        downloads = None
        print("Insufficient quota for downloads")
    
    # 5. Export to GeoPackage
    geopackage_manager = GeoPackageManager()
    geopackage_manager.create_scene_geopackage(
        scenes=results['features'],
        output_path="complete_analysis.gpkg",
        roi=roi_shapefile,  # File-based ROI support
        downloaded_files=downloads
    )
    
    return {
        'scenes': len(results['features']),
        'spatial_analysis': spatial_result,
        'temporal_analysis': temporal_result,
        'downloads': len(downloads) if downloads else 0
    }

# Run complete workflow
# results = await complete_analysis_workflow()
```

## Installation

### Standard Installation
```bash
pip install planetscope-py
```

### Enhanced Installation (with all optional features)
```bash
pip install planetscope-py[all]
```

### Development Installation
```bash
git clone https://github.com/Black-Lights/planetscope-py.git
cd planetscope-py
pip install -e .
```

### Prerequisites
- Python 3.10 or higher
- Planet API key (sign up at [planet.com](https://www.planet.com))
- Internet connection for API access
- Optional: GeoPandas for shapefile support (`pip install geopandas`)
- Optional: Enhanced dependencies for temporal analysis, asset management, and GeoPackage export

## New Features Highlights

### Temporal Analysis Module (NEW)
- **Complete Implementation**: Grid-based temporal pattern analysis with same coordinate fixes as spatial density
- **Performance Optimization**: FAST (vectorized) and ACCURATE (cell-by-cell) methods with automatic selection
- **Multiple Metrics**: Coverage days, mean/median intervals, temporal density, coverage frequency
- **Professional Outputs**: GeoTIFF export with QML styling, 4-panel summary plots, comprehensive metadata
- **ROI Integration**: Works seamlessly with all ROI input formats

### Enhanced ROI Input Support (NEW)
- **Shapefile Support**: Direct `.shp` file input with automatic CRS reprojection to WGS84
- **GeoJSON Files**: Support for `.geojson` file input with FeatureCollection handling
- **WKT Support**: WKT string input and `.wkt` file support
- **Multi-Feature Handling**: Automatic union of multiple features in shapefiles and GeoJSON files
- **CRS Handling**: Automatic reprojection from any CRS to WGS84 (required for Planet API)

### Performance Improvements
- **Temporal Analysis Speed**: 10-50x faster with FAST optimization method
- **Memory Efficiency**: Improved memory usage for large grid analyses
- **Automatic Optimization**: Smart selection between FAST and ACCURATE methods based on grid size
- **Progress Tracking**: Enhanced logging and progress reporting for long-running analyses

## Success Metrics

| Metric | Target | Current Status |
|--------|--------|----------------|
| Test Coverage | >90% | 100% (349/349 tests) |
| Python Support | 3.10+ | Implemented |
| Cross-Platform | Windows/macOS/Linux | Validated |
| API Integration | Full Planet API | Complete |
| Spatial Analysis | Multi-algorithm | Complete |
| Temporal Analysis | Grid-based patterns | Complete with FAST/ACCURATE optimization |
| ROI Input Support | Multiple formats | Complete (.shp, .geojson, .wkt, objects) |
| Asset Management | Quota monitoring | Complete |
| Data Export | Professional GeoPackage | Complete |
| Documentation | Comprehensive | Complete |

## Target Users

- **Remote sensing researchers** conducting environmental monitoring studies
- **GIS analysts** working with satellite imagery for operational applications
- **Earth observation professionals** building specialized analysis tools
- **Environmental monitoring agencies** requiring operational satellite data analysis
- **Academic institutions** engaged in remote sensing education and research
- **Commercial organizations** developing satellite imagery applications

## Development Team

**Authors**: Ammar & Umayr  
**Project Advisor**: Dr. Daniela Stroppiana  
**Supervisor**: Prof. Giovanna Venuti  
**Institution**: Politecnico di Milano - Geoinformatics Engineering Program

## Contributing

We welcome contributions! Please see our [Contributing Guide](Contributing-Guide) for details on:
- Development setup and environment configuration
- Code quality standards and linting requirements
- Testing requirements and coverage expectations
- Documentation guidelines and examples
- Pull request process and review criteria

## License

This project is licensed under the MIT License. See the [LICENSE](https://github.com/Black-Lights/planetscope-py/blob/main/LICENSE) file for details.

## Acknowledgments

- **Planet Labs PBC** for providing the Planet API and PlanetScope imagery
- **Open Source Community** for the excellent geospatial Python ecosystem
- **Politecnico di Milano** for academic support and guidance

## Support

- **Documentation**: Complete guides and API reference available in this wiki
- **GitHub Issues**: [Report bugs and request features](https://github.com/Black-Lights/planetscope-py/issues)
- **GitHub Discussions**: [Ask questions and share ideas](https://github.com/Black-Lights/planetscope-py/discussions)

---

**Note**: This project is independently developed and is not officially affiliated with Planet Labs PBC. It is designed to work with Planet's publicly available APIs following their terms of service.