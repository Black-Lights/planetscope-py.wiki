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
**Temporal Analysis**: 3D data cubes with seasonal pattern detection  
**Asset Management**: Quota monitoring and download management  
**Data Export**: Professional GeoPackage creation with imagery support  
**Python Support**: 3.10+  
**License**: MIT  

## Key Features

### Scene Discovery System
- **Advanced Search**: Spatiotemporal filtering with cloud cover, sun elevation, and quality thresholds
- **Multi-geometry Support**: Points, polygons, and complex geometries with automatic validation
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

### Temporal Analysis Engine
- **3D Spatiotemporal Data Cubes**: Multi-dimensional analysis with (lat, lon, time) dimensions using xarray
- **Seasonal Pattern Detection**: Automated identification of acquisition patterns and seasonal trends
- **Temporal Gap Analysis**: Detection and analysis of coverage gaps with severity assessment
- **Time Series Analytics**: Comprehensive temporal statistics and trend analysis
- **Cross-Platform Grid Compatibility**: Standardized temporal data structures for multi-sensor workflows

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
- **Input Validation**: Comprehensive geometry, date, and parameter validation
- **Exception Handling**: Professional error hierarchy with detailed context and troubleshooting guidance
- **Cross-Platform**: Full compatibility with Windows, macOS, and Linux environments

## Architecture

```
PlanetScope-py Architecture
├── Core Infrastructure
│   ├── Authentication & Security
│   ├── Configuration Management
│   ├── Input Validation & Utilities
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
├── Temporal Analysis Engine
│   ├── 3D Data Cubes (TemporalAnalyzer)
│   ├── Seasonal Pattern Detection
│   ├── Gap Analysis & Optimization
│   └── Time Series Analytics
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

### Use Case 2: Spatial and Temporal Density Analysis
**Perfect for**: Research applications, monitoring programs, acquisition planning
- **Spatial density calculations** using multiple optimized algorithms (rasterization, vector overlay, adaptive grid)
- **High-resolution analysis** from 3m to 1000m grid resolutions
- **Temporal pattern analysis** for acquisition frequency assessment
- **Coverage gap identification** and optimization recommendations
- **Professional visualization** with GeoTIFF export and QGIS integration
- **Performance optimization** with automatic method selection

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

### Basic Scene Search
```python
from planetscope_py import PlanetScopeQuery

# Initialize query system (automatically detects API key)
query = PlanetScopeQuery()

# Define area of interest
geometry = {
    "type": "Point",
    "coordinates": [9.1900, 45.4642]  # Milan, Italy
}

# Search for scenes
results = query.search_scenes(
    geometry=geometry,
    start_date="2025-01-01",
    end_date="2025-01-31",
    cloud_cover_max=0.2,  # 20% maximum cloud cover
    item_types=["PSScene"]
)

print(f"Found {len(results['features'])} scenes")
```

### Complete Analysis Workflow
```python
from planetscope_py import (
    PlanetScopeQuery, SpatialDensityEngine, TemporalAnalyzer,
    AssetManager, GeoPackageManager
)
from shapely.geometry import box

async def complete_analysis_workflow():
    # 1. Scene discovery
    query = PlanetScopeQuery()
    roi = box(9.04, 45.40, 9.28, 45.52)  # Milan bounding box
    
    results = query.search_scenes(
        geometry=roi,
        start_date="2024-01-01",
        end_date="2024-12-31",
        cloud_cover_max=0.3
    )
    
    # 2. Spatial analysis
    spatial_engine = SpatialDensityEngine()
    spatial_result = spatial_engine.calculate_density(results['features'], roi)
    
    # 3. Temporal analysis
    temporal_analyzer = TemporalAnalyzer()
    datacube = temporal_analyzer.create_spatiotemporal_datacube(results['features'], roi)
    temporal_patterns = temporal_analyzer.analyze_acquisition_patterns(datacube)
    
    # 4. Asset management (with user confirmation)
    asset_manager = AssetManager(query.auth)
    quota_info = await asset_manager.get_quota_info()
    
    if quota_info.remaining_area_km2 > 100:  # Check available quota
        downloads = await asset_manager.activate_and_download_assets(
            scenes=results['features'][:20],  # Download subset
            clip_to_roi=roi
        )
    else:
        downloads = None
        print("Insufficient quota for downloads")
    
    # 5. Export to GeoPackage
    geopackage_manager = GeoPackageManager()
    geopackage_manager.create_scene_geopackage(
        scenes=results['features'],
        output_path="complete_analysis.gpkg",
        roi=roi,
        downloaded_files=downloads
    )
    
    return {
        'scenes': len(results['features']),
        'spatial_analysis': spatial_result,
        'temporal_patterns': temporal_patterns,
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
- Optional: Enhanced dependencies for temporal analysis, asset management, and GeoPackage export

## Success Metrics

| Metric | Target | Current Status |
|--------|--------|----------------|
| Test Coverage | >90% | 100% (349/349 tests) |
| Python Support | 3.10+ | Implemented |
| Cross-Platform | Windows/macOS/Linux | Validated |
| API Integration | Full Planet API | Complete |
| Spatial Analysis | Multi-algorithm | Complete |
| Temporal Analysis | 3D data cubes | Complete |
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

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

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