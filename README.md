# Flask

Flask is a lightweight, flexible Python web framework designed for quick and easy web application development.
It offers minimalist design with extensive extensibility through modular components and blueprints, making it ideal for both simple applications and complex, scalable systems.

Flask is a [WSGI] web application framework built on [Werkzeug] and [Jinja].
It began as a simple wrapper around these libraries and has become one of the most popular Python web application frameworks.

Flask offers suggestions but doesn't enforce any dependencies or project layout.
It is up to the developer to choose the tools and libraries they want to use.
There are many extensions provided by the community that make adding new functionality easy.

[WSGI]: https://wsgi.readthedocs.io/
[Werkzeug]: https://werkzeug.palletsprojects.com/
[Jinja]: https://jinja.palletsprojects.com/

## Key Features

- **Minimalist Core**: Lightweight and unopinionated, giving you the flexibility to structure your application as needed
- **Modular Design**: Use blueprints to organize your application into reusable components
- **Powerful Routing**: URL routing with variable rules, HTTP method handling, and custom converters
- **Template Engine**: Integrated Jinja2 templating with auto-escaping for security
- **Development Server**: Built-in development server with interactive debugger and hot reloading
- **RESTful Support**: Easy creation of RESTful APIs with JSON support
- **Async/Await Support**: Built-in support for asynchronous routes and handlers (Flask 2.0+)
- **Extensible**: Rich ecosystem of extensions for databases, authentication, APIs, and more
- **CLI Integration**: Powerful command-line interface with custom command support
- **Testing Support**: Comprehensive testing utilities built-in

## Requirements

- Python 3.10 or newer (3.13 recommended)
- Compatible with PyPy 3.11+

## A Simple Example

```python
# save this as app.py
from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello():
    return "Hello, World!"
```

```bash
$ flask run
  * Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)
```

## Installation

### Basic Installation

It's recommended to use a virtual environment to manage dependencies:

**macOS/Linux:**
```bash
mkdir myproject
cd myproject
python3 -m venv .venv
. .venv/bin/activate
pip install Flask
```

**Windows:**
```cmd
mkdir myproject
cd myproject
py -3 -m venv .venv
.venv\Scripts\activate
pip install Flask
```

### Optional Dependencies

Flask can be installed with optional extras for additional functionality:

```bash
# Async support (for async/await routes)
pip install Flask[async]

# .env file support for flask commands
pip install Flask[dotenv]

# Install both
pip install Flask[async,dotenv]
```

### Development Installation

To install Flask for development (e.g., to contribute):

```bash
git clone https://github.com/pallets/flask.git
cd flask
python3 -m venv .venv
. .venv/bin/activate  # or .venv\Scripts\activate on Windows
pip install -e .
```

## Dependencies

Flask automatically installs these core dependencies:

- **[Werkzeug]** (>=3.1.0) - WSGI utility library implementing request/response objects
- **[Jinja]** (>=3.1.2) - Template engine for rendering HTML
- **[MarkupSafe]** (>=2.1.1) - Safely escapes untrusted input
- **[ItsDangerous]** (>=2.2.0) - Cryptographically signs data for secure session cookies
- **[Click]** (>=8.1.3) - Command-line interface framework
- **[Blinker]** (>=1.9.0) - Signal support for event handling

[MarkupSafe]: https://palletsprojects.com/p/markupsafe/
[ItsDangerous]: https://palletsprojects.com/p/itsdangerous/
[Click]: https://palletsprojects.com/p/click/
[Blinker]: https://blinker.readthedocs.io/

### Optional Dependencies

- **[python-dotenv]** - Load environment variables from `.env` files
- **[Watchdog]** - Faster and more efficient development server reloader
- **[asgiref]** (>=3.2) - Required for async/await support
- **greenlet** (>=1.0) - Required when using gevent or eventlet

[python-dotenv]: https://github.com/theskumar/python-dotenv#readme
[Watchdog]: https://pythonhosted.org/watchdog/
[asgiref]: https://github.com/django/asgiref

## Documentation

Comprehensive documentation is available at **[flask.palletsprojects.com]**.

[flask.palletsprojects.com]: https://flask.palletsprojects.com/

### API Documentation and Core Features

- **[Quickstart Guide]** - Get started with Flask in minutes
- **[Tutorial]** - Build a complete application step-by-step
- **[API Reference]** - Complete API documentation
- **[Blueprints]** - Organize your application with modular components
- **[Configuration]** - Application configuration and settings
- **[CLI]** - Command-line interface and custom commands
- **[Templates]** - Using Jinja2 templates
- **[Testing]** - Testing Flask applications
- **[Async/Await]** - Using async routes and handlers
- **[Signals]** - Event notification system
- **[Error Handling]** - Custom error pages and handlers
- **[Deployment]** - Production deployment options

[Quickstart Guide]: https://flask.palletsprojects.com/quickstart/
[Tutorial]: https://flask.palletsprojects.com/tutorial/
[API Reference]: https://flask.palletsprojects.com/api/
[Blueprints]: https://flask.palletsprojects.com/blueprints/
[Configuration]: https://flask.palletsprojects.com/config/
[CLI]: https://flask.palletsprojects.com/cli/
[Templates]: https://flask.palletsprojects.com/templating/
[Testing]: https://flask.palletsprojects.com/testing/
[Async/Await]: https://flask.palletsprojects.com/async-await/
[Signals]: https://flask.palletsprojects.com/signals/
[Error Handling]: https://flask.palletsprojects.com/errorhandling/
[Deployment]: https://flask.palletsprojects.com/deploying/

## Troubleshooting & FAQ

### Common Issues

**Import Error: "No module named flask"**
- Ensure Flask is installed: `pip install Flask`
- Verify you're using the correct virtual environment
- Check your Python path: `python -m flask --version`

**Port Already in Use**
- Error: `OSError: [Errno 98] Address already in use` (Linux/macOS) or `OSError: [WinError 10013]` (Windows)
- Solution: Specify a different port: `flask run --port 5001`
- Or find and stop the process using the port

**Templates Not Found**
- Flask looks for templates in a `templates/` directory by default
- Ensure your template files are in the correct location relative to your app
- Use `app.config['EXPLAIN_TEMPLATE_LOADING'] = True` to debug template loading

**Static Files Not Loading**
- Static files should be in a `static/` directory by default
- Access static files using `url_for('static', filename='style.css')`
- Check that the static folder path is configured correctly

**Debug Mode Not Working**
- Use `flask --app myapp run --debug` to enable debug mode
- Or set environment variable: `export FLASK_DEBUG=1` (Linux/macOS) or `set FLASK_DEBUG=1` (Windows)
- Never use debug mode in production environments

**Async Routes Not Working**
- Install async support: `pip install Flask[async]`
- Ensure you're using Python 3.10+
- Use `async def` for route functions that need async support

**Session Data Not Persisting**
- Set a secret key: `app.config['SECRET_KEY'] = 'your-secret-key'`
- Sessions are stored in signed cookies by default (not server-side)
- Check cookie size limits if storing large amounts of data

### Getting Help

- **Documentation**: [flask.palletsprojects.com]
- **Discord Chat**: [discord.gg/pallets]
- **Stack Overflow**: Tag your questions with `flask`
- **GitHub Discussions**: [github.com/pallets/flask/discussions]
- **GitHub Issues**: [github.com/pallets/flask/issues] (for bug reports)

[discord.gg/pallets]: https://discord.gg/pallets
[github.com/pallets/flask/discussions]: https://github.com/pallets/flask/discussions
[github.com/pallets/flask/issues]: https://github.com/pallets/flask/issues

## Examples

The [examples directory] contains sample applications demonstrating Flask features:

- **[Tutorial Application]** - Complete blog application from the official tutorial
- **[JavaScript Integration]** - Using Flask with JavaScript frameworks
- **[Celery Integration]** - Background task processing with Celery

[examples directory]: https://github.com/pallets/flask/tree/main/examples
[Tutorial Application]: https://github.com/pallets/flask/tree/main/examples/tutorial
[JavaScript Integration]: https://github.com/pallets/flask/tree/main/examples/javascript
[Celery Integration]: https://github.com/pallets/flask/tree/main/examples/celery

## Contributing

We welcome contributions from the community! There are many ways to contribute to Flask:

- Report bugs and request features in [GitHub Issues]
- Ask and answer questions in [GitHub Discussions] or on [Discord][discord.gg/pallets]
- Submit pull requests with bug fixes or new features
- Improve documentation
- Share your Flask projects and extensions

[GitHub Issues]: https://github.com/pallets/flask/issues

### Development Setup

1. Fork and clone the repository:
   ```bash
   git clone https://github.com/YOUR-USERNAME/flask.git
   cd flask
   ```

2. Create a virtual environment and install in editable mode:
   ```bash
   python3 -m venv .venv
   . .venv/bin/activate  # or .venv\Scripts\activate on Windows
   pip install -e .
   ```

3. Install development dependencies:
   ```bash
   pip install -r requirements/dev.txt
   # Or use tox/uv for dependency management as specified in pyproject.toml
   ```

4. Run the tests:
   ```bash
   pytest
   ```

5. Check code style:
   ```bash
   ruff check src/flask tests
   ruff format src/flask tests
   ```

### Contribution Guidelines

- Follow [PEP 8] style guidelines
- Write tests for new features and bug fixes
- Update documentation for any changed functionality
- Keep pull requests focused on a single issue or feature
- Write clear commit messages

See the full [Contributing Guide] for detailed information about:
- Setting up your development environment
- Running tests and type checkers
- Code style and formatting requirements
- Submitting pull requests
- Reporting security issues

[PEP 8]: https://peps.python.org/pep-0008/
[Contributing Guide]: https://palletsprojects.com/contributing/

## Security

To report a security vulnerability, please follow the [Pallets Security Policy].
Do not open a public GitHub issue for security vulnerabilities.

[Pallets Security Policy]: https://palletsprojects.com/security/

## Donate

The Pallets organization develops and supports Flask and the libraries it uses.
In order to grow the community of contributors and users, and allow the maintainers to devote more time to the projects, [please donate today].

[please donate today]: https://palletsprojects.com/donate

## Links

- **Documentation**: [flask.palletsprojects.com]
- **Changes**: [Changelog]
- **PyPI**: [pypi.org/project/Flask]
- **Source Code**: [github.com/pallets/flask]
- **Issue Tracker**: [GitHub Issues]
- **Discussions**: [GitHub Discussions]
- **Chat**: [Discord][discord.gg/pallets]
- **Twitter**: [@PalletsTeam]

[Changelog]: https://flask.palletsprojects.com/changes/
[pypi.org/project/Flask]: https://pypi.org/project/Flask/
[github.com/pallets/flask]: https://github.com/pallets/flask/
[@PalletsTeam]: https://twitter.com/PalletsTeam

## License

Flask is licensed under the [BSD 3-Clause License].
See the [LICENSE.txt] file for details.

[BSD 3-Clause License]: https://opensource.org/licenses/BSD-3-Clause
[LICENSE.txt]: https://github.com/pallets/flask/blob/main/LICENSE.txt
