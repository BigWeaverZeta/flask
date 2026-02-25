# Flask

Flask is a lightweight [WSGI] web application framework written in Python. It is designed
to make getting started quick and easy, with the ability to scale up to
complex applications. It began as a simple wrapper around [Werkzeug]
and [Jinja], and has become one of the most popular Python web
application frameworks.

Flask offers suggestions, but doesn't enforce any dependencies or
project layout. It is up to the developer to choose the tools and
libraries they want to use. There are many extensions provided by the
community that make adding new functionality easy.

[WSGI]: https://wsgi.readthedocs.io/
[Werkzeug]: https://werkzeug.palletsprojects.com/
[Jinja]: https://jinja.palletsprojects.com/

## Table of Contents

- [Key Features](#key-features)
- [Installation](#installation)
  - [Install with pip](#install-with-pip)
  - [Install from Source](#install-from-source)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [Documentation](#documentation)
- [Development Setup](#development-setup)
- [Testing](#testing)
- [Contributing](#contributing)
- [Donate](#donate)

## Key Features

- **Lightweight & Minimal**: Start with a simple core and add only what you need
- **Flexible**: No enforced project structure or dependencies
- **Built-in Development Server**: Includes a debugger and auto-reloader
- **RESTful Request Handling**: Simple routing with decorators
- **Jinja2 Templating**: Powerful template engine with inheritance
- **WSGI 1.0 Compliant**: Works with any WSGI server
- **Unicode Support**: Full Unicode support for text handling
- **Secure Cookies**: Client-side sessions with cryptographic signing
- **Extensive Documentation**: Comprehensive guides and API reference
- **Extensions Ecosystem**: Rich collection of community extensions
- **Async Support**: Supports async views and handlers
- **CLI Integration**: Built-in command-line interface via Click

## Installation

### Python Version

Flask requires Python 3.10 or newer.

### Install with pip

We recommend using a virtual environment to manage dependencies:

```bash
# Create a project directory
mkdir myproject
cd myproject

# Create and activate a virtual environment
python3 -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install Flask
pip install Flask
```

### Install from Source

To install the latest development version from source:

```bash
# Clone the repository
git clone https://github.com/pallets/flask.git
cd flask

# Create and activate a virtual environment
python3 -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install in development mode with dependencies
pip install -e ".[dev]"
```

## Quick Start

### A Minimal Application

Create a file named `app.py`:

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello():
    return "Hello, World!"
```

Run the application:

```bash
$ flask run
 * Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)
```

### Adding Routes and Templates

```python
from flask import Flask, render_template, request, jsonify

app = Flask(__name__)

@app.route("/")
def index():
    return render_template("index.html")

@app.route("/api/greet", methods=["POST"])
def greet():
    name = request.json.get("name", "World")
    return jsonify({"message": f"Hello, {name}!"})

@app.route("/user/<username>")
def show_user(username):
    return f"User: {username}"

if __name__ == "__main__":
    app.run(debug=True)
```

### Using Debug Mode

Enable debug mode for automatic reloading and interactive debugger:

```bash
$ flask run --debug
```

Or set the environment variable:

```bash
$ export FLASK_DEBUG=1
$ flask run
```

## Configuration

Flask can be configured in multiple ways:

### From Python Objects

```python
app.config.from_object('config.ProductionConfig')
```

### From Environment Variables

```python
app.config.from_prefixed_env()
```

Set environment variables with the `FLASK_` prefix:

```bash
export FLASK_SECRET_KEY="your-secret-key"
export FLASK_DEBUG=true
```

### Common Configuration Options

| Option | Description |
|--------|-------------|
| `DEBUG` | Enable debug mode |
| `SECRET_KEY` | Secret key for sessions and security |
| `SERVER_NAME` | Server name and port |
| `SESSION_COOKIE_SECURE` | Secure cookie flag |
| `MAX_CONTENT_LENGTH` | Maximum request size |

See the [Configuration documentation](docs/config.rst) for all available options.

## Documentation

Comprehensive documentation is available in the `/docs` folder:

| Document | Description |
|----------|-------------|
| [Installation](docs/installation.rst) | Detailed installation guide |
| [Quickstart](docs/quickstart.rst) | Getting started tutorial |
| [Tutorial](docs/tutorial/) | Complete application tutorial |
| [Configuration](docs/config.rst) | Configuration options |
| [Templating](docs/templating.rst) | Jinja2 template guide |
| [Testing](docs/testing.rst) | Testing Flask applications |
| [Blueprints](docs/blueprints.rst) | Modular applications |
| [Extensions](docs/extensions.rst) | Using and creating extensions |
| [Deploying](docs/deploying/) | Deployment options |
| [API Reference](docs/api.rst) | Complete API documentation |

**Online Documentation**: [https://flask.palletsprojects.com/](https://flask.palletsprojects.com/)

### Building the Documentation

```bash
# Install documentation dependencies
pip install -e ".[docs]"

# Build HTML documentation
cd docs
make dirhtml
```

The built documentation will be in `docs/_build/dirhtml/`.

## Development Setup

### Prerequisites

- Python 3.10+
- [uv](https://github.com/astral-sh/uv) (recommended) or pip

### Setting Up the Development Environment

```bash
# Clone the repository
git clone https://github.com/pallets/flask.git
cd flask

# Create a virtual environment and install dependencies
python3 -m venv .venv
source .venv/bin/activate

# Install development dependencies
pip install -e ".[dev,tests,typing,docs]"

# Install pre-commit hooks
pip install pre-commit
pre-commit install
```

### Code Style

This project uses:
- **Ruff** for linting and formatting
- **mypy** and **pyright** for type checking

Run style checks:

```bash
# Run all pre-commit hooks
pre-commit run --all-files

# Or run individual tools
ruff check .
ruff format .
mypy
pyright
```

## Testing

Flask uses [pytest](https://docs.pytest.org/) for testing.

### Running Tests

```bash
# Run all tests
pytest

# Run with verbose output
pytest -v

# Run specific test file
pytest tests/test_basic.py

# Run tests with coverage
pytest --cov=flask --cov-report=html
```

### Using Tox

Run tests across multiple Python versions:

```bash
# Install tox
pip install tox tox-uv

# Run all test environments
tox

# Run specific environment
tox -e py313
tox -e style
tox -e typing
```

### Available Test Environments

| Environment | Description |
|-------------|-------------|
| `py3.10` - `py3.13` | Test on specific Python versions |
| `pypy3.11` | Test on PyPy |
| `tests-min` | Test with minimum dependency versions |
| `tests-dev` | Test with development dependency versions |
| `style` | Run code style checks |
| `typing` | Run type checkers |
| `docs` | Build documentation |

## Contributing

We welcome contributions! There are many ways to contribute:

- **Report bugs** by opening issues
- **Request features** or improvements
- **Answer questions** from other users
- **Submit pull requests** with bug fixes or features
- **Improve documentation**

See the [Pallets Contributing Guide](https://palletsprojects.com/contributing/) for detailed information on:
- Setting up a development environment
- Running tests
- Code style guidelines
- Submitting pull requests

### Quick Contribution Steps

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes and add tests
4. Run the test suite: `pytest`
5. Run style checks: `pre-commit run --all-files`
6. Commit your changes: `git commit -m "Add my feature"`
7. Push to your fork: `git push origin feature/my-feature`
8. Open a Pull Request

## Donate

The Pallets organization develops and supports Flask and the libraries
it uses. In order to grow the community of contributors and users, and
allow the maintainers to devote more time to the projects, [please
donate today](https://palletsprojects.com/donate).

## Links

- **Documentation**: [https://flask.palletsprojects.com/](https://flask.palletsprojects.com/)
- **Changes**: [https://flask.palletsprojects.com/page/changes/](https://flask.palletsprojects.com/page/changes/)
- **Source Code**: [https://github.com/pallets/flask/](https://github.com/pallets/flask/)
- **Issue Tracker**: [https://github.com/pallets/flask/issues/](https://github.com/pallets/flask/issues/)
- **Chat**: [https://discord.gg/pallets](https://discord.gg/pallets)
