# PlanetScope-py

> **Professional Python library for PlanetScope satellite imagery analysis**

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![Phase 1 Complete](https://img.shields.io/badge/Phase%201-Complete-green.svg)](#current-status)
[![Test Coverage](https://img.shields.io/badge/coverage-100%25-brightgreen.svg)](#testing)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

##  Project Overview

PlanetScope-py is a comprehensive Python library designed for remote sensing researchers, GIS analysts, and Earth observation professionals who need reliable tools for working with PlanetScope satellite imagery. The library provides a robust foundation for scene inventory management and sophisticated spatial-temporal analysis workflows.

##  Current Status

**Current Phase**: Phase 1 Complete (Foundation)  
**Test Coverage**: 147/147 tests passing (100%)  
**Python Support**: 3.10+  
**License**: MIT  

###  Phase 1: Foundation (Complete)
- **Authentication System**: Hierarchical API key detection with secure credential management
- **Configuration Management**: Multi-source configuration with environment variable support
- **Input Validation**: Comprehensive geometry, date, and parameter validation
- **Exception Handling**: Professional error hierarchy with detailed context and troubleshooting guidance
- **Security**: API key masking, secure session management, and credential protection
- **Cross-Platform**: Full compatibility with Windows, macOS, and Linux environments

###  Phase 2: Planet API Integration (In Development)
- Scene discovery and search functionality
- Metadata processing and analysis
- Rate limiting and retry strategies
- API response caching and optimization

###  Planned Phases
- **Phase 3**: Spatial Analysis Engine (Planned)
- **Phase 4**: Temporal Analysis and Grid Compatibility (Planned)
- **Phase 5**: Output Management and Integration (Planned)
- **Phase 6**: Integration Testing and Documentation (Planned)

##  Use Cases

### Use Case 1: Complete Scene Inventory and Metadata Analysis
- Automated scene discovery through Planet API integration
- Advanced metadata analysis capabilities
- Flexible output options for data acquisition workflows

### Use Case 2: Spatial and Temporal Density Analysis
- Spatial density calculations using multiple optimized algorithms
- Temporal pattern analysis for acquisition frequency assessment
- Cross-platform grid compatibility for multi-sensor workflows

##  Documentation

- **[[Installation & Setup](https://claude.ai/chat/Installation-&-Setup)](Installation-&-Setup)** - Get started with planetscope-py
- **[[Authentication Guide](https://claude.ai/chat/Authentication-Guide)](Authentication-Guide)** - Configure your Planet API credentials
- **[[Phase 1: Foundation](https://claude.ai/chat/f2d0a1d7-f9da-44f6-be74-bdaf705b9d30)](Phase-1:-Foundation)** - Core utilities and infrastructure
- **[[API Reference](https://claude.ai/chat/API-Reference)](API-Reference)** - Complete function documentation
- **[[Tutorials & Examples](https://claude.ai/chat/Tutorials-&-Examples)](Tutorials-&-Examples)** - Step-by-step guides
- **[[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting)** - Common issues and solutions

##  Quick Start

```python
from planetscope_py import PlanetAuth, PlanetScopeConfig

# Initialize authentication (auto-detects API key)
auth = PlanetAuth()
print(f"Authentication successful: {auth.is_authenticated}")

# Get authenticated session for API calls
session = auth.get_session()
response = session.get("https://api.planet.com/data/v1/")
print(f"Planet API status: {response.status_code}")

# Access configuration settings
config = PlanetScopeConfig()
print(f"Base URL: {config.base_url}")
```

##  Target Users

- **Remote sensing researchers** conducting environmental monitoring studies
- **GIS analysts** working with satellite imagery
- **Earth observation professionals** building specialized tools
- **Environmental monitoring agencies** requiring operational satellite data analysis
- **Academic institutions** engaged in remote sensing education and research

##  Development Team

**Authors**: Ammar & Umayr  
**Project Advisor**: Dr. Daniela Stroppiana  
**Supervisor**: Prof. Giovanna Venuti  
**Institution**: Politecnico di Milano - Geoinformatics Engineering Program

##  Success Metrics

| Metric | Target | Current Status |
|--------|--------|----------------|
| Test Coverage | >90% |  100% (147/147 tests) |
| Python Support | 3.10+ |  Implemented |
| Cross-Platform | Windows/macOS/Linux |  Validated |
| Documentation | Comprehensive |  In Progress |

##  Contributing

We welcome contributions! Please see our [[Contributing Guide](https://claude.ai/chat/Contributing-Guide)](Contributing-Guide) for details on:
- Development setup
- Code quality standards
- Testing requirements
- Documentation guidelines

##  License

This project is licensed under the MIT License. See the [[LICENSE](https://claude.ai/chat/LICENSE)](LICENSE) file for details.

##  Acknowledgments

- **Planet Labs PBC** for providing the Planet API and PlanetScope imagery
- **Open Source Community** for the excellent geospatial Python ecosystem

---

**Note**: This project is independently developed and is not officially affiliated with Planet Labs PBC. It is designed to work with Planet's publicly available APIs following their terms of service.