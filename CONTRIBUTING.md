# Contributing to HBOptimize

Thank you for your interest in contributing to HBOptimize! This document provides guidelines for contributing to the project.

## Getting Started

1. **Fork the repository** on GitHub
2. **Clone your fork** locally:
   ```bash
   git clone https://github.com/YOUR-USERNAME/HBOptimize.git
   cd HBOptimize
   ```
3. **Install in development mode**:
   ```bash
   pip install -e ".[dev]"
   ```

## Development Workflow

### 1. Create a Branch

```bash
git checkout -b feature/your-feature-name
```

Use descriptive branch names:
- `feature/` for new features
- `fix/` for bug fixes
- `docs/` for documentation improvements
- `refactor/` for code refactoring

### 2. Make Your Changes

- Write clear, documented code
- Follow the existing code style
- Add tests for new functionality
- Update documentation as needed

### 3. Run Tests

```bash
# Run all tests
pytest test/ -v

# Run specific test
pytest test/test_basic.py -v

# Run with coverage
pytest test/ --cov=hboptimize --cov-report=html
```

### 4. Check Code Quality

```bash
# Format code
black src/ test/

# Lint code
ruff check src/ test/

# Type check
mypy src/hboptimize --ignore-missing-imports
```

### 5. Commit Your Changes

Write clear commit messages:
```bash
git add .
git commit -m "feat: add support for new acquisition function"
```

Follow conventional commits format:
- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `test:` - Adding or updating tests
- `refactor:` - Code refactoring
- `perf:` - Performance improvements
- `chore:` - Maintenance tasks

### 6. Push and Create Pull Request

```bash
git push origin feature/your-feature-name
```

Then create a Pull Request on GitHub.

## Code Style Guidelines

### Python Code

- Follow PEP 8 style guide
- Use type hints for all functions
- Maximum line length: 100 characters
- Use meaningful variable names
- Add docstrings to all public functions/classes

### Docstring Format

Use Google-style docstrings:

```python
def my_function(param1: int, param2: str) -> bool:
    """
    Brief description of function.
    
    Longer description if needed, explaining the purpose
    and behavior of the function.
    
    Args:
        param1: Description of param1
        param2: Description of param2
        
    Returns:
        Description of return value
        
    Raises:
        ValueError: When param1 is negative
        
    Example:
        >>> my_function(42, "hello")
        True
    """
    pass
```

## Adding New Features

### 1. Acquisition Functions

Create a new file in `src/hboptimize/core/`:

```python
from __future__ import annotations
import numpy as np

class MyAcquisition:
    def __init__(self, surrogate):
        self.surr = surrogate
        self.incumbent = None
    
    def value(self, x_vec: np.ndarray) -> float:
        """Compute acquisition value at x_vec."""
        # Implementation
        pass
```

### 2. Surrogate Models

Extend the surrogate base in `src/hboptimize/core/surrogate.py`.

### 3. Risk Estimators

Inherit from `RiskEstimator` in `src/hboptimize/risk/base.py`:

```python
from .base import RiskEstimator

class MyRisk(RiskEstimator):
    def evaluate(self, cfg):
        """Evaluate configuration and return (mean, std, metadata)."""
        # Implementation
        pass
```

## Testing Guidelines

### Writing Tests

- Place tests in `test/` directory
- Use descriptive test names: `test_feature_behavior`
- Test edge cases and error conditions
- Use fixtures for common setup

Example:
```python
def test_search_space_roundtrip():
    """Test that to_array/from_array is consistent."""
    space = SearchSpace({'x': Real(0, 1)})
    cfg = {'x': 0.5}
    
    arr = space.to_array(cfg)
    reconstructed = space.from_array(arr)
    
    assert abs(cfg['x'] - reconstructed['x']) < 1e-6
```

### Test Coverage

- Aim for >80% code coverage
- Focus on critical paths and edge cases
- Test both success and failure cases

## Documentation

### Adding Documentation

1. Update relevant `.md` files in `docs/`
2. Add docstrings to new code
3. Update README.md if adding major features
4. Add examples for new functionality

### Building Docs Locally

```bash
pip install -e ".[docs]"
mkdocs serve
```

Visit http://127.0.0.1:8000 to preview.

## Pull Request Process

1. **Update CHANGELOG.md** with your changes
2. **Ensure all tests pass** on your branch
3. **Update documentation** as needed
4. **Write a clear PR description** explaining:
   - What changes you made
   - Why you made them
   - How to test them
5. **Link related issues** if applicable

### PR Checklist

- [ ] Tests pass locally
- [ ] Code follows style guidelines
- [ ] Documentation updated
- [ ] CHANGELOG.md updated
- [ ] No breaking changes (or clearly documented)
- [ ] Branch is up to date with main

## Reporting Bugs

### Before Reporting

1. Check existing issues
2. Try latest version
3. Create minimal reproduction example

### Bug Report Template

```markdown
**Describe the bug**
Clear description of what's wrong.

**To Reproduce**
Minimal code example:
\```python
# Your code here
\```

**Expected behavior**
What you expected to happen.

**Environment**
- OS: [e.g., Ubuntu 22.04]
- Python version: [e.g., 3.11]
- HBOptimize version: [e.g., 0.1.0]

**Additional context**
Any other relevant information.
```

## Feature Requests

We welcome feature requests! Please:

1. Check if it's already requested
2. Explain the use case
3. Describe expected behavior
4. Consider implementation approach

## Code of Conduct

- Be respectful and inclusive
- Welcome newcomers
- Focus on constructive feedback
- Assume good intentions

## Questions?

- Open a GitHub Issue for questions
- Check existing documentation
- Review examples in `examples/`

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

Thank you for contributing to HBOptimize! 🚀
