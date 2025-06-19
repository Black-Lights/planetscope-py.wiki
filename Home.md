# PlanetScope-py

> **Professional Python library for PlanetScope satellite imagery analysis**

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![Phase Complete](https://img.shields.io/badge/Planet%20API-Complete-green.svg)](#current-status)
[![Test Coverage](https://img.shields.io/badge/coverage-100%25-brightgreen.svg)](#testing)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Project Overview

PlanetScope-py is a comprehensive Python library designed for remote sensing researchers, GIS analysts, and Earth observation professionals who need reliable tools for working with PlanetScope satellite imagery. The library provides a complete foundation for satellite imagery workflows, from scene discovery to advanced metadata analysis.

## Current Status

**Current Phase**: Planet API Integration Complete  
**Test Coverage**: 255/255 tests passing (100%)  
**Real Planet API**: Fully integrated and tested  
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
└── Advanced Features
    ├── Batch Processing
    ├── Quality Assessment
    └── Performance Monitoring
```

## Use Cases

### Use Case 1: Scene Discovery & Quality Assessment
**Perfect for**: Data acquisition workflows, operational monitoring
- Automated scene discovery through Planet API integration
- Advanced quality filtering with custom criteria
- Comprehensive metadata analysis and quality scoring
- Flexible output options for downstream analysis workflows

### Use Case 2: Spatial and Temporal Analysis
**Perfect for**: Research applications, monitoring programs
- Spatial density calculations using multiple optimized algorithms
- Temporal pattern analysis for acquisition frequency assessment
- Coverage gap identification and optimization recommendations
- Cross-platform compatibility for multi-sensor workflows

## Development Roadmap

### Planet API Integration (Complete)
- **Scene Discovery**: Advanced search with spatiotemporal filtering
- **Metadata Processing**: Comprehensive quality assessment and analysis
- **Rate Limiting**: Intelligent API request management with circuit breaker
- **Batch Operations**: Multi-region processing with error recovery

### Spatial Analysis Engine (Planned)
- Spatial density calculations with multiple algorithms
- Temporal pattern analysis and gap detection
- Grid compatibility and coordinate system support
- Advanced coverage statistics

### Visualization and Export (Planned)  
- Interactive mapping and visualization
- Timeline and density plotting
- Export capabilities (GeoJSON, CSV, GeoTIFF)
- Report generation and documentation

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

### Advanced Metadata Analysis
```python
from planetscope_py import MetadataProcessor
from planetscope_py.utils import validate_geometry, calculate_area_km2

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

### Authentication Setup
```python
from planetscope_py import PlanetAuth

# Automatic authentication (detects from environment or config files)
auth = PlanetAuth()
print(f"Authentication successful: {auth.is_authenticated}")

# Get authenticated session for API calls
session = auth.get_session()
response = session.get("https://api.planet.com/data/v1/")
print(f"Planet API status: {response.status_code}")
```

## Documentation

### Getting Started
- **[Installation & Setup](Installation-&-Setup)** - Get started with planetscope-py
- **[Authentication Guide](Authentication-Guide)** - Configure your Planet API credentials

### Core Features
- **[Scene Discovery](Scene-Discovery)** - Advanced scene search and filtering
- **[Metadata Analysis](Metadata-Analysis)** - Comprehensive quality assessment
- **[Rate Limiting & Performance](Rate-Limiting-and-Performance)** - Performance optimization

### Examples
- **[Examples & Tutorials](Examples-and-Tutorials)** - Real-world workflow examples
- **[Advanced Workflows](Advanced-Workflows)** - Complex multi-step processes
- **[Performance Monitoring](Performance-Monitoring)** - System monitoring and optimization

### Reference
- **[Core API Reference](Core-API-Reference)** - Authentication, configuration, utilities
- **[Planet API Reference](Planet-API-Reference)** - Scene discovery, metadata processing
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

## Success Metrics

| Metric | Target | Current Status |
|--------|--------|----------------|
| Test Coverage | >90% | 100% (255/255 tests) |
| Python Support | 3.10+ | Implemented |
| Cross-Platform | Windows/macOS/Linux | Validated |
| API Integration | Full Planet API | Complete |
| Documentation | Comprehensive | In Progress |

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