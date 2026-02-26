# Development Guide

# git-ai Development Guide

Version: 1.0
Last Updated: 2026-02-26

---

## Getting Started

### Prerequisites

- Python 3.9 or higher
- Git 2.0 or higher
- pip or pipx
- Virtual environment tool (venv, virtualenv, or conda)

### Initial Setup

```bash
# Clone the repository
git clone https://github.com/yourusername/git-ai.git
cd git-ai

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install in development mode
pip install -e ".[dev]"

# Verify installation
git-ai --version
```

---

## Project Structure

```
git-ai/
├── src/
│   └── git_ai/
│       ├── __init__.py
│       ├── cli.py              # CLI entry point
│       ├── config.py           # Configuration management
│       ├── diff_engine.py      # Git diff processing
│       ├── security.py         # Secret detection and filtering
│       ├── prompt.py           # LLM prompt construction
│       ├── formatter.py        # Commit message formatting
│       ├── commit.py           # Git commit execution
│       ├── providers/
│       │   ├── __init__.py
│       │   ├── base.py         # Base provider interface
│       │   ├── openai.py       # OpenAI implementation
│       │   ├── bedrock.py      # AWS Bedrock implementation
│       │   ├── anthropic.py    # Anthropic implementation
│       │   └── ollama.py       # Ollama implementation
│       └── utils/
│           ├── __init__.py
│           ├── logger.py       # Logging utilities
│           └── validators.py   # Input validation
├── tests/
│   ├── unit/
│   │   ├── test_config.py
│   │   ├── test_diff_engine.py
│   │   ├── test_security.py
│   │   ├── test_formatter.py
│   │   └── test_providers.py
│   ├── integration/
│   │   ├── test_pipeline.py
│   │   └── test_git_integration.py
│   └── fixtures/
│       ├── sample_diffs/
│       └── mock_responses/
├── docs/
│   ├── git-ai.md              # PRD
│   ├── architecture.md         # Technical architecture
│   ├── development.md          # This file
│   ├── api-reference.md        # API documentation
│   └── user-guide.md           # User documentation
├── pyproject.toml              # Project metadata and dependencies
├── README.md                   # Project overview
├── LICENSE                     # License file
└── .gitignore                  # Git ignore patterns
```

---

## Development Workflow

### 1. Create a Feature Branch

```bash
git checkout -b feature/your-feature-name
```

### 2. Make Changes

Follow the coding standards outlined below.

### 3. Run Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=git_ai --cov-report=html

# Run specific test file
pytest tests/unit/test_config.py

# Run with verbose output
pytest -v
```

### 4. Format and Lint

```bash
# Format code
black src/ tests/

# Sort imports
isort src/ tests/

# Lint
ruff check src/ tests/

# Type check
mypy src/
```

### 5. Commit Changes

```bash
# Use conventional commits
git add .
git commit -m "feat(providers): add ollama support"
```

### 6. Push and Create PR

```bash
git push origin feature/your-feature-name
# Create pull request on GitHub
```

---

## Coding Standards

### Python Style Guide

- Follow PEP 8
- Use type hints for all functions
- Maximum line length: 100 characters
- Use docstrings for all public functions and classes

### Example Function

```python
from typing import Optional

def parse_commit_message(
    raw_message: str,
    max_length: int = 72
) -> Optional[CommitMessage]:
    """
    Parse and validate a commit message.
    
    Args:
        raw_message: The raw commit message from LLM
        max_length: Maximum length for commit summary
        
    Returns:
        Parsed CommitMessage object or None if invalid
        
    Raises:
        ValueError: If message format is invalid
    """
    # Implementation
    pass
```

### Naming Conventions

- Classes: `PascalCase`
- Functions/methods: `snake_case`
- Constants: `UPPER_SNAKE_CASE`
- Private methods: `_leading_underscore`

### Import Order

1. Standard library imports
2. Third-party imports
3. Local application imports

```python
import os
from typing import List, Optional

import click
from openai import OpenAI

from git_ai.config import Config
from git_ai.providers.base import BaseProvider
```

---

## Testing Guidelines

### Unit Tests

Test individual components in isolation.

```python
import pytest
from git_ai.security import SecurityFilter

def test_detect_aws_key():
    """Test AWS key detection."""
    diff = "AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE"
    filter = SecurityFilter()
    
    result = filter.scan_for_secrets(diff)
    
    assert result.has_secrets is True
    assert "aws_key" in result.detected_patterns
```

### Integration Tests

Test component interactions.

```python
import pytest
from git_ai.cli import main

def test_full_pipeline_with_mock_provider(tmp_path, monkeypatch):
    """Test complete pipeline with mocked provider."""
    # Setup test git repo
    repo = tmp_path / "test_repo"
    repo.mkdir()
    # ... setup git repo with staged changes
    
    # Mock provider response
    def mock_generate(prompt):
        return "feat(test): add test feature"
    
    monkeypatch.setattr("git_ai.providers.openai.OpenAIProvider.generate", mock_generate)
    
    # Run CLI
    result = main(["--dry-run"])
    
    assert result.exit_code == 0
    assert "feat(test)" in result.output
```

### Test Fixtures

Create reusable test data.

```python
# tests/conftest.py
import pytest

@pytest.fixture
def sample_diff():
    """Provide a sample git diff."""
    return """
diff --git a/src/main.py b/src/main.py
index 1234567..abcdefg 100644
--- a/src/main.py
+++ b/src/main.py
@@ -1,3 +1,6 @@
+def new_function():
+    return "Hello"
+
 def main():
     print("Hello World")
"""

@pytest.fixture
def mock_config():
    """Provide a test configuration."""
    return Config(
        default_provider="openai",
        model="gpt-4o-mini",
        max_diff_size=20000,
        temperature=0.2,
    )
```

---

## Building and Packaging

### Project Configuration

`pyproject.toml`:

```toml
[build-system]
requires = ["setuptools>=65.0", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "git-ai"
version = "1.0.0"
description = "AI-powered conventional commits for terminal developers"
authors = [{name = "Your Name", email = "your.email@example.com"}]
readme = "README.md"
requires-python = ">=3.9"
license = {text = "MIT"}
keywords = ["git", "ai", "commit", "cli"]
classifiers = [
    "Development Status :: 4 - Beta",
    "Intended Audience :: Developers",
    "License :: OSI Approved :: MIT License",
    "Programming Language :: Python :: 3.9",
    "Programming Language :: Python :: 3.10",
    "Programming Language :: Python :: 3.11",
]

dependencies = [
    "click>=8.0",
    "pyyaml>=6.0",
    "httpx>=0.24",
    "openai>=1.0",
    "boto3>=1.28",
    "anthropic>=0.7",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.0",
    "pytest-asyncio>=0.21",
    "pytest-cov>=4.0",
    "black>=23.0",
    "isort>=5.12",
    "ruff>=0.1",
    "mypy>=1.0",
]

[project.scripts]
git-ai = "git_ai.cli:main"

[tool.black]
line-length = 100
target-version = ["py39"]

[tool.isort]
profile = "black"
line_length = 100

[tool.ruff]
line-length = 100
target-version = "py39"

[tool.mypy]
python_version = "3.9"
warn_return_any = true
warn_unused_configs = true
disallow_untyped_defs = true
```

### Build Package

```bash
# Install build tools
pip install build

# Build distribution
python -m build

# Output: dist/git-ai-1.0.0.tar.gz and dist/git_ai-1.0.0-py3-none-any.whl
```

### Local Installation

```bash
# Install from local build
pip install dist/git_ai-1.0.0-py3-none-any.whl

# Or install in editable mode for development
pip install -e .
```

---

## Debugging

### Enable Debug Logging

```bash
# Set environment variable
export GIT_AI_LOG_LEVEL=DEBUG

# Or use CLI flag
git-ai --verbose
```

### Debug Configuration

```python
# src/git_ai/utils/logger.py
import logging
import os

def setup_logger():
    level = os.getenv("GIT_AI_LOG_LEVEL", "INFO")
    logging.basicConfig(
        level=getattr(logging, level),
        format="%(asctime)s - %(name)s - %(levelname)s - %(message)s"
    )
    return logging.getLogger("git-ai")
```

### Common Issues

**Issue**: Provider API calls failing
```bash
# Check API key
echo $OPENAI_API_KEY

# Test with verbose logging
git-ai --verbose --dry-run
```

**Issue**: Git diff not detected
```bash
# Verify staged changes
git diff --cached

# Check git repository
git status
```

**Issue**: Import errors
```bash
# Reinstall in development mode
pip install -e ".[dev]"

# Verify installation
pip show git-ai
```

---

## Adding a New Provider

### Step 1: Create Provider File

```python
# src/git_ai/providers/newprovider.py
from typing import Optional
from git_ai.providers.base import BaseProvider
from git_ai.config import Config

class NewProvider(BaseProvider):
    """Implementation for NewProvider API."""
    
    def __init__(self, config: Config):
        self.config = config
        self.api_key = config.api_keys.get("newprovider")
        # Initialize client
    
    async def generate(self, prompt: str) -> str:
        """Generate commit message using NewProvider."""
        # Implementation
        pass
    
    def validate_config(self) -> bool:
        """Validate NewProvider configuration."""
        return self.api_key is not None
```

### Step 2: Register Provider

```python
# src/git_ai/providers/__init__.py
from git_ai.providers.openai import OpenAIProvider
from git_ai.providers.newprovider import NewProvider

PROVIDERS = {
    "openai": OpenAIProvider,
    "newprovider": NewProvider,
}
```

### Step 3: Add Tests

```python
# tests/unit/test_providers.py
import pytest
from git_ai.providers.newprovider import NewProvider

@pytest.mark.asyncio
async def test_newprovider_generate(mock_config):
    """Test NewProvider generation."""
    provider = NewProvider(mock_config)
    result = await provider.generate("test prompt")
    assert result is not None
```

### Step 4: Update Documentation

Add provider to `docs/user-guide.md` and `docs/api-reference.md`.

---

## Performance Profiling

### Profile Execution Time

```python
import cProfile
import pstats

def profile_pipeline():
    profiler = cProfile.Profile()
    profiler.enable()
    
    # Run pipeline
    main()
    
    profiler.disable()
    stats = pstats.Stats(profiler)
    stats.sort_stats("cumulative")
    stats.print_stats(20)

if __name__ == "__main__":
    profile_pipeline()
```

### Measure API Call Time

```python
import time
from functools import wraps

def timing_decorator(func):
    @wraps(func)
    async def wrapper(*args, **kwargs):
        start = time.time()
        result = await func(*args, **kwargs)
        elapsed = time.time() - start
        print(f"{func.__name__} took {elapsed:.2f}s")
        return result
    return wrapper

@timing_decorator
async def generate(self, prompt: str) -> str:
    # Implementation
    pass
```

---

## Release Process

### Version Bumping

```bash
# Update version in pyproject.toml
# Update CHANGELOG.md

# Commit version bump
git commit -am "chore: bump version to 1.1.0"

# Tag release
git tag -a v1.1.0 -m "Release v1.1.0"

# Push tag
git push origin v1.1.0
```

### Publishing to PyPI

```bash
# Install twine
pip install twine

# Build package
python -m build

# Upload to TestPyPI first
twine upload --repository testpypi dist/*

# Test installation
pip install --index-url https://test.pypi.org/simple/ git-ai

# Upload to PyPI
twine upload dist/*
```

---

## Contributing Guidelines

### Pull Request Process

1. Fork the repository
2. Create a feature branch
3. Make your changes with tests
4. Ensure all tests pass
5. Update documentation
6. Submit pull request with clear description

### PR Checklist

- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] Code formatted with black
- [ ] Type hints added
- [ ] Conventional commit messages
- [ ] No breaking changes (or documented)

### Code Review Criteria

- Code quality and readability
- Test coverage
- Performance impact
- Security considerations
- Documentation completeness

---

## Troubleshooting

### Tests Failing

```bash
# Clear pytest cache
pytest --cache-clear

# Run tests in verbose mode
pytest -vv

# Run specific failing test
pytest tests/unit/test_config.py::test_load_config -vv
```

### Type Checking Errors

```bash
# Run mypy with verbose output
mypy src/ --show-error-codes

# Ignore specific errors (use sparingly)
# type: ignore[error-code]
```

### Import Issues

```bash
# Verify package structure
python -c "import git_ai; print(git_ai.__file__)"

# Check PYTHONPATH
echo $PYTHONPATH

# Reinstall package
pip uninstall git-ai
pip install -e .
```

---

## Resources

### Documentation

- [Python Packaging Guide](https://packaging.python.org/)
- [Click Documentation](https://click.palletsprojects.com/)
- [pytest Documentation](https://docs.pytest.org/)

### Tools

- [Black](https://black.readthedocs.io/) - Code formatter
- [Ruff](https://docs.astral.sh/ruff/) - Fast linter
- [mypy](https://mypy.readthedocs.io/) - Type checker

### Community

- GitHub Issues: Report bugs and request features
- Discussions: Ask questions and share ideas
- Contributing: See CONTRIBUTING.md

---

## Next Steps

1. Set up your development environment
2. Run the test suite to verify setup
3. Pick an issue from the backlog
4. Start coding!

Happy coding!
