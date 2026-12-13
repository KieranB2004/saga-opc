# Genetic Algorithm for Optical Proximity Correction

![Python Version](https://img.shields.io/badge/python-3.9+-blue.svg)  
![License](https://img.shields.io/badge/license-MIT-green.svg)

---

## AI Usage Disclosure

This project was developed with AI assistance using OpenCode tooling. All files include AI usage disclosure headers at the top for academic integrity compliance. The University of Alberta Student Academic Integrity Policy applies: all AI-generated code must be independently verified by the student. AI model used was Qwen 3.5 9b on a 128k context.

**Date of initial AI-assisted development:** November 09, 2026

---

## Project Overview

### Purpose

This project develops a Python-based computational simulator for simplified 193 nm deep ultraviolet (DUV) photolithography optical proximity correction (OPC). 

---

## Features

- Fourier-domain optical simulation using FFT-based scalar diffraction theory
- Simple threshold resist model for predicted pattern formation  
- Genetic algorithm with configurable population size, crossover, mutation

### Project Limitations

- Simplified scalar imaging model (not full industry-standard optical simulation)
- Coherent illumination approximation (no partial coherence initially)
- Threshold-based resist model (no complex chemical kinetics)
- Rectangular feature representation only  

---

## Requirements

### Python Version

- Python 3.9 or higher

### Dependencies

Install with: `pip install -r requirements.txt`

Required packages (see `requirements.txt`):
- numpy (numerical computing)
- scipy (scientific functions, FFT)
- matplotlib (visualization)  
- scikit-learn (Gaussian process models)
- pyyaml (configuration parsing)
- pytest (testing framework)

### Hardware Requirements

- Minimal: Any modern laptop (4+ GB RAM recommended)
- Recommended: 8+ GB RAM for larger pattern simulations
- GPU not required (CPU-based computation)

---

## Installation

```bash
# Clone or navigate to repository
cd /path/to/opencode-engineering-validation

# Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # On Linux/Mac
# Or: venv\Scripts\activate on Windows

# Install dependencies
pip install -r requirements.txt

# Verify installation
python -c "import numpy, scipy, matplotlib, sklearn; print('All packages installed successfully')"
```

---

## Usage

run tests/test_ga/test_ga.py



---

## Configuration

All simulation parameters are controlled via YAML files in `config/` directory:

- **config/parameters.yaml** - Primary configuration with all tunable parameters
  - Population size, crossover settings
  - Grid resolution, optical parameters

### Key Configuration Parameters

```yaml
optimization:
  population_size: 15              # GA individuals per generation
  max_generations: 30              # Termination limit

optics:
  wavelength_nm: 0.193             # 193 nm DUV exposure
  numerical_aperture: 0.93         # NA value (fixed initially)
  grid_resolution_px_per_um: 5    # ~200nm/pixel resolution
```


## Academic Integrity Notice

This project uses AI assistance for scaffolding, documentation templates, and explanation. **All student implementations must be independently verified** as per University of Alberta Student Academic Integrity Policy:

- Students should complete TODO markers in each file
- AI-generated code must be reviewed and tested by the student
- All final implementations are student responsibility

See `AI_USAGE.md` for detailed disclosure documentation (to be created).


## License

MIT License - see `LICENSE` file (to be created) for details.

---

## Acknowledgments

- Academic supervision and guidance provided throughout development
- OpenCode platform for AI-assisted scaffolding  
- University of Alberta computational research resources

---
