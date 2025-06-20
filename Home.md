# PlanetScope-py

> **Professional Python library for PlanetScope satellite imagery analysis**

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![Library Complete](https://img.shields.io/badge/Library%20Status-Complete-green.svg)](#current-status)
[![Test Coverage](https://img.shields.io/badge/coverage-100%25-brightgreen.svg)](#testing)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Project Overview

PlanetScope-py is a comprehensive Python library designed for remote sensing researchers, GIS analysts, and Earth observation professionals who need reliable tools for working with PlanetScope satellite imagery. The library provides a complete foundation for satellite imagery workflows, from scene discovery to advanced spatial-temporal density analysis.

## Current Status

**Library Status**: Complete with Advanced Spatial Analysis  
**Test Coverage**: 280/280 tests passing (100%)  
**Real Planet API**: Fully integrated and tested  
**Spatial Analysis**: Three computational methods implemented  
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

### Advanced Performance System
- **Intelligent Rate Limiting**: Per-endpoint rate limiting with automatic detection
- **Circuit Breaker Pattern**: Prevents cascading failures during API issues
- **Retry Logic**: Exponential backoff with jitter for maximum reliability
- **Performance Monitoring**: Real-time metrics and system health monitoring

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
└── Advanced Features
    ├── Batch Processing
    ├── Quality Assessment
    ├── Performance Monitoring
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

### Spatial Density Analysis
```python
from planetscope_py import SpatialDensityEngine, DensityConfig, DensityMethod
from shapely.geometry import box

# Define region of interest
roi = box(9.04, 45.40, 9.28, 45.52)  # Milan bounding box

# Configure spatial analysis
config = DensityConfig(
    resolution=30.0,  # 30m grid resolution
    method=DensityMethod.AUTO  # Automatic method selection
)

# Initialize spatial analysis engine
engine = SpatialDensityEngine(config)

# Calculate spatial density
density_result = engine.calculate_density(
    scene_footprints=results['features'],
    roi_geometry=roi
)

print(f"Analysis completed using {density_result.method_used.value} method")
print(f"Grid size: {density_result.grid_info['width']}×{density_result.grid_info['height']}")
print(f"Density range: {density_result.stats['min']}-{density_result.stats['max']} scenes per cell")
```

### Advanced Metadata Analysis
```python
from planetscope_py import MetadataProcessor

# Process metadata for quality assessment
processor = MetadataProcessor()
assessment = processor.assess_coverage_quality(
    scenes=results["features"],
    target_geometry=geometry
)

print(f"Total scenes: {assessment['total_scenes']}")
print(f"Quality distribution: {assessment['quality_analysis']['suitability_distribution']}")
print(f"Recommendations: {assessment['recommendations']}")
```

## Documentation Structure

### Getting Started
- **[Installation & Setup](Installation-&-Setup)** - Get started with planetscope-py
- **[Authentication Guide](Authentication-Guide)** - Configure your Planet API credentials

### Core Features
- **[Scene Discovery](Scene-Discovery)** - Advanced scene search and filtering
- **[Metadata Analysis](Metadata-Analysis)** - Comprehensive quality assessment
- **[Spatial Density Analysis](Spatial-Density-Analysis)** - Multi-algorithm spatial analysis
- **[Visualization & Export](Visualization-&-Export)** - GeoTIFF export and visualization
- **[Rate Limiting & Performance](Rate-Limiting-and-Performance)** - Performance optimization

### Advanced Features
- **[Computational Methods](Computational-Methods)** - Rasterization, vector overlay, adaptive grid
- **[Performance Optimization](Performance-Optimization)** - Method selection and tuning
- **[High Resolution Analysis](High-Resolution-Analysis)** - 3m grid analysis and considerations

### Examples
- **[Examples & Tutorials](Examples-and-Tutorials)** - Real-world workflow examples
- **[Spatial Analysis Examples](Spatial-Analysis-Examples)** - Density analysis workflows

### Reference
- **[Core API Reference](Core-API-Reference)** - Authentication, configuration, utilities
- **[Planet API Reference](Planet-API-Reference)** - Scene discovery, metadata processing
- **[Spatial Analysis API Reference](Spatial-Analysis-API-Reference)** - Density engine, configuration, methods
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions

## Target Users

- **Remote sensing researchers** conducting environmental monitoring studies
- **GIS analysts** working with satellite imagery for operational applications
- **Earth observation professionals** building specialized analysis tools
- **Environmental monitoring agencies** requiring operational satellite data analysis
- **Academic institutions** engaged in remote sensing education and research
- **Commercial organizations** developing satellite imagery applications

## Installation

### Standard Installation
```bash
pip install planetscope-py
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
- Optional: rasterio, geopandas, matplotlib for spatial analysis features

## Success Metrics

| Metric | Target | Current Status |
|--------|--------|----------------|
| Test Coverage | >90% | 100% (280/280 tests) |
| Python Support | 3.10+ | Implemented |
| Cross-Platform | Windows/macOS/Linux | Validated |
| API Integration | Full Planet API | Complete |
| Spatial Analysis | Multi-algorithm | Complete |
| Documentation | Comprehensive | Complete |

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