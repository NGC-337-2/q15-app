# pytest-aws-pipeline

A simple Python application demonstrating a basic addition function with testing via `pytest` and a CI/CD pipeline configuration using AWS CodeBuild.

## Project Structure
```text
pytest-aws-pipeline/
├── app.py              # Main application containing the add function
├── test_app.py         # Unit tests using pytest
├── requirements.txt    # Project dependencies
└── buildspec.yml       # AWS CodeBuild configuration
```

## Local Development Setup

Follow these steps to run the application and tests locally.

### 1. Create and Activate a Virtual Environment
- **On Windows:**
  ```cmd
  python -m venv venv
  venv\Scripts\activate
  ```
- **On macOS/Linux:**
  ```bash
  python3 -m venv venv
  source venv/bin/activate
  ```

### 2. Install Dependencies
```cmd
pip install -r requirements.txt
```

### 3. Run the Application
```cmd
python app.py
```
This will run the basic `add` function with test values and print the result.

### 4. Run Tests
To run the automated tests, simply execute:
```cmd
pytest
```

## AWS CodeBuild Configuration

This project includes a `buildspec.yml` file for use with AWS CodeBuild. The pipeline performs the following phases:
1. **Install**: Installs the dependencies from `requirements.txt`.
2. **Build**: Echoes a starting message.
3. **Post Build**: Runs `pytest` to execute all unit tests.
