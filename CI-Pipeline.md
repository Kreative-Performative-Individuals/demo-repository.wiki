# CI Pipeline Overview

The continuous integration (CI) pipeline is designed to ensure code quality, consistency, and reliability with each code commit or pull request. This document outlines the various stages of the CI pipeline, describing the purpose and process for each check.

The document must be updated whenever new stages are added to the pipeline

## Pipeline Trigger

The pipeline is configured to run on two main events:
- **Push**: Any time code is pushed to the repository.
- **Pull Request**: Whenever a pull request is opened, updated, or reopened.

## Pipeline Stages

### 1. Code Formatting Check
   - **Purpose**: Ensures the codebase follows a consistent formatting style, which improves readability and maintainability.
   - **Tool Used**: [Black](https://github.com/psf/black), an opinionated Python code formatter.
   - **Process**: 
      - Sets up the Python environment.
      - Installs Black.
      - Runs Black in "check" mode, verifying that the code adheres to Black's formatting without applying changes. If formatting issues are detected, Black will provide a diff of required changes.

### 2. Linting Check
   - **Purpose**: Identifies and flags potential issues in the codebase, such as unused imports or variables, syntax errors, and other linting issues.
   - **Tool Used**: [Ruff](https://github.com/charliermarsh/ruff), a fast Python linter.
   - **Process**: 
     - Checks out the code.
     - Sets up Python and installs Ruff.
     - Runs Ruff to lint the codebase and outputs results directly on GitHub for easy visibility and tracking.

### 3. Type Checking
   - **Purpose**: Verifies type annotations to catch potential bugs due to type mismatches before they reach production.
   - **Tool Used**: [MyPy](https://github.com/python/mypy), a static type checker for Python.
   - **Process**:
     - Checks out the code.
     - Sets up Python and installs MyPy.
     - Runs MyPy on the codebase, checking type annotations for consistency and correctness.

### 4. Code Style (PEP8) Check
   - **Purpose**: Ensures adherence to the Python PEP8 coding standard, promoting uniformity across the codebase.
   - **Tool Used**: [Flake8](https://github.com/PyCQA/flake8), a tool for enforcing coding style.
   - **Process**:
     - Checks out the code.
     - Sets up Python and installs Flake8.
     - Runs Flake8, verifying PEP8 compliance and flagging any deviations.

### 5. Testing with Coverage
   - **Purpose**: Executes unit tests and measures code coverage to ensure code quality and test completeness.
   - **Tools Used**: [pytest](https://docs.pytest.org/) for testing and [coverage.py](https://github.com/nedbat/coveragepy) for coverage measurement.
   - **Process**:
     - Checks out the code and installs necessary dependencies.
     - Runs `pytest` to execute tests and `coverage` to collect coverage data.
     - Generates a coverage report, summarizing code coverage statistics.
     - Uploads the coverage report to [Codecov](https://about.codecov.io/) for visibility and tracking (requires a Codecov token stored in GitHub Secrets).

---

## Summary

This CI pipeline enables consistent code quality checks, ensuring that code meets:
 - Formatting
 - Linting
 - Type-checking
 - Style
 - Testing 

standards before merging into the main branch. Following this pipeline reduces the risk of introducing bugs, promotes high code quality, and maintains a clean, maintainable codebase.