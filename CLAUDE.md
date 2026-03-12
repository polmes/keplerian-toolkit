# CLAUDE.md — Keplerian Toolkit

This file provides context for AI assistants working in this repository.

## Project Overview

**Keplerian Toolkit (ktk)** is an astrodynamics library (v0.1.0, MIT) that provides algorithms for converting between different osculating and mean orbital elements. The core is written in **C++20** and exposed to Python via **pybind11** bindings.

Author: Pol Mesalles

---

## Repository Structure

```
keplerian-toolkit/
├── CMakeLists.txt          # Root build configuration (reads version from pyproject.toml)
├── pyproject.toml          # Python package metadata and build settings (scikit-build-core)
├── README.md
├── include/state/          # Public C++ headers (.hpp)
│   ├── CartesianState.hpp
│   └── OsculatingState.hpp # Placeholder — not yet implemented
├── src/                    # C++ implementation (.cpp)
│   ├── Constants.hpp       # Earth physical constants (EARTH namespace)
│   └── state/
│       ├── CartesianState.cpp
│       └── OsculatingState.cpp  # Placeholder
├── bindings/               # pybind11 Python bindings
│   ├── CMakeLists.txt
│   ├── ktk.cpp             # Module entry point; declares binding functions
│   └── state/
│       └── ktk_CartesianState.cpp
├── python/ktk/             # Pure-Python package layer
│   ├── __init__.py         # Re-exports from compiled _ktk module
│   └── utils/
│       └── utils.py        # to_datetimes() helper
└── tests/
    ├── CMakeLists.txt
    ├── cpp/
    │   └── Test_CartesianState.cpp   # C++ unit tests (CTest)
    └── python/
        └── test_bindings.py          # Python tests (pytest)
```

---

## Build System

### Version Source of Truth

The project version lives **only** in `pyproject.toml`. `CMakeLists.txt` parses it with a regex:

```cmake
file(READ "pyproject.toml" PYPROJECT_TOML)
string(REGEX MATCH "version = \"([0-9]+.[0-9]+.[0-9]+)\"" _ ${PYPROJECT_TOML})
```

Always update `pyproject.toml` when bumping the version — never set it in CMake directly.

### Dependencies (managed via CMake FetchContent)

| Dependency | Version | Source |
|---|---|---|
| Eigen | 3.4.0 | `https://gitlab.com/libeigen/eigen.git` |
| pybind11 | v2.11.1 | `https://github.com/pybind/pybind11` |

Dependencies are downloaded automatically at configure time. **Do not add git submodules** — the project explicitly migrated away from them to FetchContent.

### CMake Options

| Option | Default | Description |
|---|---|---|
| `BUILD_TESTS` | `ON` | Build C++ unit tests |
| `BUILD_BINDINGS` | `OFF` | Build Python bindings (set `ON` by `pip install`) |
| `BUILD_STUBS` | `OFF` | Generate `.pyi` stubs via `pybind11-stubgen` |

---

## Development Workflows

### C++ Shared Library

```bash
mkdir build && cd build/
cmake .. -DCMAKE_BUILD_TYPE=Release
cmake --build . --target all
```

To install headers and the shared library to a local development prefix:

```bash
cmake .. -DCMAKE_BUILD_TYPE=Release -DDEVELOPMENT_INSTALL=ON
cmake --build . --target install
```

### Python Package

```bash
python -m venv .venv && source .venv/bin/activate
pip install -v .        # standard install
pip install -v .[dev]   # includes pytest
```

`pip install` invokes scikit-build-core, which runs CMake with `-DBUILD_BINDINGS=ON -DBUILD_STUBS=ON` automatically (see `pyproject.toml → [tool.scikit-build]`).

### Running Tests

**C++ tests (CTest):**
```bash
cd build/
ctest .
```

**Python tests (pytest):**
```bash
pytest
```

`pytest` is configured in `pyproject.toml` to always run the `tests/` directory:

```toml
[tool.pytest.ini_options]
addopts = ["tests"]
```

---

## Code Conventions

### C++

- **Standard**: C++20 (`set(CMAKE_CXX_STANDARD 20)`)
- **Warnings**: `-Wall -Wextra -Wpedantic` (MSVC: `/W4`) — treat all warnings seriously
- **Naming**:
  - Classes: `PascalCase` (e.g., `CartesianState`, `OsculatingState`)
  - Functions/methods: `snake_case` (e.g., `position()`, `velocity()`)
  - Constants: `SCREAMING_SNAKE_CASE` inside a named namespace (e.g., `EARTH::EQUATORIAL_RADIUS`)
- **Headers**: `.hpp` extension; public headers go in `include/`, private helpers stay in `src/`
- **Linear algebra**: Use `Eigen::Vector3d` for 3D vectors; `double` precision throughout
- **Units**: SI units — meters [m] for distances, meters³/seconds² [m³/s²] for gravitational constants; annotate units in comments

### Python Bindings

- One binding registration function per class/file, named `ktk_<ClassName>` (e.g., `ktk_CartesianState`)
- Register functions are declared in `bindings/ktk.cpp` and defined in `bindings/state/`
- Use `pybind11/eigen.h` for automatic Eigen ↔ NumPy array conversion
- Expose only the public C++ API; do not expose internal helpers

### Python Package

- **Naming**: `snake_case` for functions and variables
- **Type hints**: Modern syntax (`list[float]`, not `List[float]`) — requires Python 3.10+
- `python/ktk/__init__.py` re-exports everything from the compiled `_ktk` extension module
- Pure-Python utilities go under `python/ktk/utils/`

---

## Key Domain Concepts

- **CartesianState**: An orbital state vector defined by a position (`Eigen::Vector3d`, meters) and velocity (`Eigen::Vector3d`, m/s) in an inertial frame.
- **OsculatingState** *(in progress)*: Orbital state expressed as classical Keplerian elements (semi-major axis, eccentricity, inclination, etc.) at a given epoch.
- **Earth constants** (`src/Constants.hpp`, `EARTH` namespace):
  - `EQUATORIAL_RADIUS = 6378137.0` m (WGS-84)
  - `GRAVITATIONAL_CONSTANT = 3.986005e14` m³/s² (EGM96)

---

## What Is Not Yet Implemented

- `OsculatingState`: Header and `.cpp` files exist but are empty placeholders
- Actual osculating ↔ Cartesian conversion algorithms
- CI/CD pipeline
- API documentation

When implementing these, follow the patterns established by `CartesianState`.

---

## Things to Avoid

- **Do not add git submodules** — use CMake `FetchContent` instead
- **Do not set the version** anywhere except `pyproject.toml`
- **Do not add dependencies** to `CMakeLists.txt` without also updating `pyproject.toml` (for Python builds) if the dependency is needed for bindings
- **Do not use float** for orbital computations — always `double`
- **Do not skip compiler warnings** — fix them instead
