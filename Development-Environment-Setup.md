# Development Environment Setup

Set up Django Mercury for development on Windows, macOS, and Linux.

## System Requirements

### **Required**
- **Python 3.8-3.12** (3.10+ recommended)
- **Git** for version control
- **2GB+ free disk space**

### **Optional (for C extensions)**
- **C compiler** (GCC, Clang, or MSVC)
- **Make** (for Linux/macOS)
- **Visual Studio Build Tools** (for Windows)

## Quick Setup (All Platforms)

### 1. Clone Repository
```bash
git clone https://github.com/80-20-Human-In-The-Loop/Django-Mercury-Performance-Testing.git
cd Django-Mercury-Performance-Testing
```

### 2. Create Virtual Environment
```bash
# All platforms
python -m venv venv

# Activate (Linux/macOS)
source venv/bin/activate

# Activate (Windows)
venv\Scripts\activate
```

### 3. Install Dependencies
```bash
# Development installation (includes pytest, coverage, black, isort, mypy, flake8, ruff)
pip install -e ".[dev]"

# Verify installation
python -c "import django_mercury; print(f'✅ Django Mercury {django_mercury.__version__} installed')"
```

## Platform-Specific Setup

### **Linux (Ubuntu/Debian)**

#### **Install System Dependencies**
```bash
# Required packages
sudo apt update
sudo apt install python3-dev build-essential git

# Optional: for better development experience
sudo apt install python3-venv python3-pip
```

#### **C Extension Development**
```bash
# Install development tools
sudo apt install gcc make libc6-dev

# Optional: For enhanced stack unwinding (improves debugging)
sudo apt install libunwind-dev

# Verify C compiler
gcc --version
```

#### **Build C Extensions**
```bash
# Build C libraries
cd django_mercury/c_core
make clean && make

# Run C tests
cd ../..
./c_test_runner.sh test
```

### **macOS**

#### **Install Xcode Command Line Tools**
```bash
xcode-select --install
```

#### **Install Python (if needed)**
```bash
# Using Homebrew (recommended)
brew install python@3.10

# Or download from python.org
```

#### **C Extension Development**
```bash
# Verify tools are available
clang --version
make --version

# Build C extensions
cd django_mercury/c_core
make clean && make
```

#### **macOS-Specific Notes**
- **Apple Silicon (M1/M2)**: C extensions are supported
- **Universal Binaries**: Built automatically for distribution
- **Deployment Target**: Set to macOS 10.9 for compatibility

### **Windows**

#### **Install Python**
- Download from [python.org](https://www.python.org/downloads/windows/)
- Check "Add Python to PATH"
- Check "Install pip"

#### **Install Git**
- Download from [git-scm.com](https://git-scm.com/download/win)
- Use Git Bash or PowerShell

#### **C Extension Development (Optional)**
```powershell
# Install Visual Studio Build Tools
# Download from: https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio

# Or install via chocolatey
choco install visualstudio2022buildtools
```

#### **Build C Extensions (if tools available)**
```bash
# In Git Bash or PowerShell from project root
python setup.py build_ext --inplace

# Or use pure Python mode if build fails
set DJANGO_MERCURY_PURE_PYTHON=1
pip install -e ".[dev]"
```

#### **Windows-Specific Notes**
- **Pure Python Fallback**: Works without C compiler - set `DJANGO_MERCURY_PURE_PYTHON=1`
- **PowerShell vs Git Bash**: Both work, Git Bash recommended
- **Path Issues**: Use forward slashes in paths
- **Environment Variables**: Use `$env:VAR="value"` in PowerShell or `set VAR=value` in CMD

## Verify Your Setup

### **Run All Tests**
```bash
# Python tests with coverage
python test_runner.py --coverage --verbose

# C tests (Linux/macOS only)
./c_test_runner.sh test

# Check code style (requires dev dependencies)
black --check django_mercury/
ruff check django_mercury/  # Note: Ruff config is in pyproject.toml

# Type checking
mypy django_mercury/

# Import sorting
isort --check-only django_mercury/
```

### **Expected Output**
```
Starting Timed Test Run
==================================================
Legend: 🟢 <0.1s | 🟡 0.1-0.5s | 🔴 >0.5s | 💀 >2s
==================================================

Running: tests.core.test_colors ... 🟢 0.023s PASS
Running: tests.core.test_metrics ... 🟢 0.045s PASS
Running: tests.integration.test_django_integration ... 🟡 0.156s PASS
Running: tests.django_integration.test_mercury_config ... 🟢 0.067s PASS

PERFORMANCE SUMMARY
Total time: 3.2s
Tests: 45+ passed, 0 failed
Coverage: 78-85% (varies by platform)

📊 Test Performance Distribution:
🟢 Fast (<0.1s):     85%
🟡 Medium (0.1-0.5s): 12% 
🔴 Slow (>0.5s):      3%
💀 Very Slow (>2s):   0%
```

## Development Tools Setup

### **Dependency Details**

The `.[dev]` installation includes these tools:
- **pytest** & **pytest-cov**: Testing framework with coverage
- **black**: Code formatting (configured in pyproject.toml)
- **ruff**: Fast Python linter (replaces flake8)
- **isort**: Import sorting
- **mypy**: Static type checking
- **coverage**: Coverage reporting for test_runner.py

### **IDE Configuration**

#### **VS Code (Recommended)**
Install extensions:
```json
{
    "recommendations": [
        "ms-python.python",
        "ms-python.black-formatter", 
        "charliermarsh.ruff",
        "ms-vscode.cpptools"
    ]
}
```

#### **Settings.json**
```json
{
    "python.defaultInterpreterPath": "./venv/bin/python",
    "python.linting.enabled": true,
    "python.formatting.provider": "black",
    "python.linting.ruffEnabled": true
}
```

#### **PyCharm**
- Set interpreter to `./venv/bin/python`
- Enable Black formatting
- Configure Ruff linting
- Set up C/C++ plugin for C extensions

### **Pre-commit Hooks** (Optional)
```bash
# Install pre-commit
pip install pre-commit

# Install hooks
pre-commit install

# Test hooks
pre-commit run --all-files
```

### **Debug Configuration**

#### **VS Code launch.json**
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Python: Test Runner",
            "type": "python",
            "request": "launch",
            "program": "${workspaceFolder}/test_runner.py",
            "args": ["--verbose"],
            "console": "integratedTerminal"
        },
        {
            "name": "Python: C Test Runner",
            "type": "python", 
            "request": "launch",
            "program": "${workspaceFolder}/c_test_runner.sh",
            "args": ["test"],
            "console": "integratedTerminal"
        }
    ]
}
```

## Project Structure Understanding

```
Django-Mercury-Performance-Testing/
├── django_mercury/              # Main package
│   ├── __init__.py             # Public API exports
│   ├── c_core/                 # C extensions
│   ├── python_bindings/        # Python implementation
│   ├── documentation/          # API docs
│   └── examples/               # Usage examples
├── tests/                      # Test suite
│   ├── core/                   # Core functionality tests
│   ├── integration/            # Integration tests
│   └── conftest.py             # Test configuration
├── test_runner.py              # Custom test runner
├── c_test_runner.sh            # C extension tests
├── pyproject.toml              # Project configuration
└── README.md                   # Project overview
```

## Troubleshooting

### **Common Issues**

#### **"No module named 'django_mercury'"**
```bash
# Reinstall in development mode
pip uninstall django-mercury-performance
pip install -e ".[dev]"

# Or if you installed from PyPI:
pip uninstall django-mercury-performance
pip install django-mercury-performance
```

#### **C Extension Build Fails**
```bash
# Use pure Python fallback
# Linux/macOS:
export DJANGO_MERCURY_PURE_PYTHON=1

# Windows PowerShell:
$env:DJANGO_MERCURY_PURE_PYTHON="1"

# Windows CMD:
set DJANGO_MERCURY_PURE_PYTHON=1

# Then install:
pip install -e ".[dev]"
```

#### **Tests Fail on Import**
```bash
# Check Python path
python -c "import sys; print('\n'.join(sys.path))"

# Reinstall dependencies
pip install -r requirements.txt
```

#### **Permission Errors (Linux/macOS)**
```bash
# Don't use sudo with pip
# If you did, fix permissions:
sudo chown -R $USER:$USER ~/.local/
```

### **Platform-Specific Issues**

#### **Linux: `gcc: command not found`**
```bash
sudo apt install build-essential

# For better C extension features:
sudo apt install libunwind-dev
```

#### **macOS: `xcrun: error: invalid active developer path`**
```bash
xcode-select --install
```

#### **Windows: `Microsoft Visual C++ 14.0 is required`**
- Install Visual Studio Build Tools
- Or use pure Python mode:
  ```cmd
  # Windows CMD:
  set DJANGO_MERCURY_PURE_PYTHON=1
  
  # Windows PowerShell:
  $env:DJANGO_MERCURY_PURE_PYTHON="1"
  ```

## Performance Optimization

### **Development Mode Optimizations**
```bash
# Disable coverage for faster tests
python test_runner.py --no-coverage

# Run specific test modules
python test_runner.py --module core

# Use pure Python for debugging
# Linux/macOS:
export DJANGO_MERCURY_PURE_PYTHON=1
# Windows PowerShell:
$env:DJANGO_MERCURY_PURE_PYTHON="1"
# Windows CMD:
set DJANGO_MERCURY_PURE_PYTHON=1
```

### **C Extension Development**
```bash
# Debug builds (slower but easier to debug)
cd django_mercury/c_core
make debug

# Release builds (optimized)
make release

# Profile C code
make profile
```

## Getting Help

- **Setup Issues**: [Getting Help](Getting-Help)
- **Platform Problems**: Ask in GitHub Discussions
- **C Extension Help**: Tag C maintainers in issues
- **General Questions**: Community Discord

---

**Your development environment is ready! Time to start contributing!**

*Next: [Contributing Quick Start](Contributing-Quick-Start)*