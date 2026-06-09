# QA Agent POC - Contributing Guidelines

## How to Contribute

Thank you for your interest in contributing to the QA Agent POC! This document provides guidelines for contributing.

## Getting Started

1. Fork the repository
2. Clone your fork: `git clone https://github.com/YOUR_USERNAME/qa-agent-poc.git`
3. Create a new branch: `git checkout -b feature/your-feature-name`
4. Make your changes
5. Commit your changes: `git commit -am 'Add your message'`
6. Push to the branch: `git push origin feature/your-feature-name`
7. Submit a Pull Request

## Development Setup

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Install development dependencies
pip install pytest-cov black flake8 mypy
```

## Code Standards

### Python Style
- Follow PEP 8
- Use 4 spaces for indentation
- Max line length: 100 characters

### Naming Conventions
- Classes: `CamelCase` (e.g., `TestCaseGenerator`)
- Functions: `snake_case` (e.g., `generate_test_cases`)
- Constants: `UPPER_SNAKE_CASE` (e.g., `TEST_DATA`)

### Documentation
- All classes need docstrings
- All methods need docstrings
- Use type hints for function parameters

### Code Formatting
```bash
# Format code with black
black agent/

# Check code style
flake8 agent/

# Type checking
mypy agent/
```

## Testing

```bash
# Run all tests
pytest automation_scripts/ -v

# Run specific test
pytest automation_scripts/test_login.py::TestLoginFeature::test_login_with_valid_credentials -v

# Run with coverage
pytest automation_scripts/ -v --cov=automation_scripts
```

## Commit Message Guidelines

- Use imperative mood ("Add feature" not "Added feature")
- First line should be 50 characters or less
- Reference issues when relevant: "Fixes #123"
- Example: `Add support for API requirements parsing`

## Pull Request Process

1. Update README.md with any new features or changes
2. Update ARCHITECTURE.md if you change architecture
3. Add/update tests for new functionality
4. Ensure all tests pass: `pytest -v`
5. Ensure code style passes: `flake8`
6. Provide clear PR description with:
   - What changes were made
   - Why these changes were needed
   - Any testing performed

## Feature Requests

Create an issue with:
- Clear title describing the feature
- Detailed description of the feature
- Use cases and benefits
- Possible implementation approach

## Bug Reports

Create an issue with:
- Clear title describing the bug
- Steps to reproduce
- Expected behavior
- Actual behavior
- Environment (Python version, OS, etc.)
- Attached screenshots/logs if applicable

## Code Review Process

- All PRs require at least one review
- Address feedback and make updates
- Once approved, maintainers will merge

## Areas for Contribution

### Easy
- Documentation improvements
- Bug fixes
- Test case enhancements
- Code cleanup

### Medium
- Support for new requirement formats (JSON, YAML)
- Additional test case templates
- Performance optimizations

### Hard
- New automation framework support (Playwright, Cypress)
- ML-based test optimization
- Advanced requirement parsing

## Questions?

- Check existing issues and documentation
- Create a new issue for discussions
- Contact maintainers directly

## Code of Conduct

- Be respectful and inclusive
- Welcome diverse perspectives
- Help others learn and grow
- Report inappropriate behavior

Thank you for contributing!
