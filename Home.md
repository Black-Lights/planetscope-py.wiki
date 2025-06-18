<html>
<body>
<!--StartFragment--><html><head></head><body><h1>PlanetScope-py</h1>
<blockquote>
<p><strong>Professional Python library for PlanetScope satellite imagery analysis</strong></p>
</blockquote>
<p><a href="https://www.python.org/downloads/"><img src="https://img.shields.io/badge/python-3.10+-blue.svg" alt="Python 3.10+"></a>
<a href="https://claude.ai/chat/f2d0a1d7-f9da-44f6-be74-bdaf705b9d30#current-status"><img src="https://img.shields.io/badge/Phase%201-Complete-green.svg" alt="Phase 1 Complete"></a>
<a href="https://claude.ai/chat/f2d0a1d7-f9da-44f6-be74-bdaf705b9d30#testing"><img src="https://img.shields.io/badge/coverage-100%25-brightgreen.svg" alt="Test Coverage"></a>
<a href="https://claude.ai/chat/LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT"></a></p>
<h2> Project Overview</h2>
<p>PlanetScope-py is a comprehensive Python library designed for remote sensing researchers, GIS analysts, and Earth observation professionals who need reliable tools for working with PlanetScope satellite imagery. The library provides a robust foundation for scene inventory management and sophisticated spatial-temporal analysis workflows.</p>
<h2> Current Status</h2>
<p><strong>Current Phase</strong>: Phase 1 Complete (Foundation)<br>
<strong>Test Coverage</strong>: 147/147 tests passing (100%)<br>
<strong>Python Support</strong>: 3.10+<br>
<strong>License</strong>: MIT</p>
<h3> Phase 1: Foundation (Complete)</h3>
<ul>
<li><strong>Authentication System</strong>: Hierarchical API key detection with secure credential management</li>
<li><strong>Configuration Management</strong>: Multi-source configuration with environment variable support</li>
<li><strong>Input Validation</strong>: Comprehensive geometry, date, and parameter validation</li>
<li><strong>Exception Handling</strong>: Professional error hierarchy with detailed context and troubleshooting guidance</li>
<li><strong>Security</strong>: API key masking, secure session management, and credential protection</li>
<li><strong>Cross-Platform</strong>: Full compatibility with Windows, macOS, and Linux environments</li>
</ul>
<h3> Phase 2: Planet API Integration (In Development)</h3>
<ul>
<li>Scene discovery and search functionality</li>
<li>Metadata processing and analysis</li>
<li>Rate limiting and retry strategies</li>
<li>API response caching and optimization</li>
</ul>
<h3> Planned Phases</h3>
<ul>
<li><strong>Phase 3</strong>: Spatial Analysis Engine (Planned)</li>
<li><strong>Phase 4</strong>: Temporal Analysis and Grid Compatibility (Planned)</li>
<li><strong>Phase 5</strong>: Output Management and Integration (Planned)</li>
<li><strong>Phase 6</strong>: Integration Testing and Documentation (Planned)</li>
</ul>
<h2> Use Cases</h2>
<h3>Use Case 1: Complete Scene Inventory and Metadata Analysis</h3>
<ul>
<li>Automated scene discovery through Planet API integration</li>
<li>Advanced metadata analysis capabilities</li>
<li>Flexible output options for data acquisition workflows</li>
</ul>
<h3>Use Case 2: Spatial and Temporal Density Analysis</h3>
<ul>
<li>Spatial density calculations using multiple optimized algorithms</li>
<li>Temporal pattern analysis for acquisition frequency assessment</li>
<li>Cross-platform grid compatibility for multi-sensor workflows</li>
</ul>
<h2> Documentation</h2>
<ul>
<li><strong><a href="https://claude.ai/chat/Installation-&amp;-Setup">Installation &amp; Setup</a></strong> - Get started with planetscope-py</li>
<li><strong><a href="https://claude.ai/chat/Authentication-Guide">Authentication Guide</a></strong> - Configure your Planet API credentials</li>
<li><strong><a href="https://claude.ai/chat/f2d0a1d7-f9da-44f6-be74-bdaf705b9d30">Phase 1: Foundation</a></strong> - Core utilities and infrastructure</li>
<li><strong><a href="https://claude.ai/chat/API-Reference">API Reference</a></strong> - Complete function documentation</li>
<li><strong><a href="https://claude.ai/chat/Tutorials-&amp;-Examples">Tutorials &amp; Examples</a></strong> - Step-by-step guides</li>
<li><strong><a href="https://claude.ai/chat/Troubleshooting">Troubleshooting</a></strong> - Common issues and solutions</li>
</ul>
<h2>🔧 Quick Start</h2>
<pre><code class="language-python">from planetscope_py import PlanetAuth, PlanetScopeConfig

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
</code></pre>
<h2> Target Users</h2>
<ul>
<li><strong>Remote sensing researchers</strong> conducting environmental monitoring studies</li>
<li><strong>GIS analysts</strong> working with satellite imagery</li>
<li><strong>Earth observation professionals</strong> building specialized tools</li>
<li><strong>Environmental monitoring agencies</strong> requiring operational satellite data analysis</li>
<li><strong>Academic institutions</strong> engaged in remote sensing education and research</li>
</ul>
<h2> Development Team</h2>
<p><strong>Authors</strong>: Ammar &amp; Umayr<br>
<strong>Project Advisor</strong>: Dr. Daniela Stroppiana<br>
<strong>Supervisor</strong>: Prof. Giovanna Venuti<br>
<strong>Institution</strong>: Politecnico di Milano - Geoinformatics Engineering Program</p>
<h2> Success Metrics</h2>

Metric | Target | Current Status
-- | -- | --
Test Coverage | >90% |  100% (147/147 tests)
Python Support | 3.10+ |  Implemented
Cross-Platform | Windows/macOS/Linux |  Validated
Documentation | Comprehensive |  In Progress


<h2> Contributing</h2>
<p>We welcome contributions! Please see our <a href="https://claude.ai/chat/Contributing-Guide">Contributing Guide</a> for details on:</p>
<ul>
<li>Development setup</li>
<li>Code quality standards</li>
<li>Testing requirements</li>
<li>Documentation guidelines</li>
</ul>
<h2> License</h2>
<p>This project is licensed under the MIT License. See the <a href="https://claude.ai/chat/LICENSE">LICENSE</a> file for details.</p>
<h2> Acknowledgments</h2>
<ul>
<li><strong>Planet Labs PBC</strong> for providing the Planet API and PlanetScope imagery</li>
<li><strong>Open Source Community</strong> for the excellent geospatial Python ecosystem</li>
</ul>
<hr>
<p><strong>Note</strong>: This project is independently developed and is not officially affiliated with Planet Labs PBC. It is designed to work with Planet's publicly available APIs following their terms of service.</p></body></html><!--EndFragment-->
</body>
</html># PlanetScope-py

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