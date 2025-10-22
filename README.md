# Flask

Flask is a lightweight [WSGI] web application framework. It is designed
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

## Installing

Install and update from [PyPI] using an installer such as [pip]:

```
$ pip install -U flask
```

[PyPI]: https://pypi.org/project/Flask/
[pip]: https://pip.pypa.io/en/stable/getting-started/

## A Simple Example

```python
# save this as app.py
from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello():
    return "Hello, World!"
```

```
$ flask run
  * Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)
```

## Key Features

- **Minimalist Design**: Flask provides a simple core with sensible defaults, allowing you to choose the tools and libraries that best fit your project.
- **Modular and Extensible**: Build applications using [blueprints] to organize your code into reusable components. A rich ecosystem of [extensions] adds capabilities like database integration, form validation, authentication, and more.
- **Flexible Routing**: Define URL routes with ease using decorators, with support for dynamic URL patterns and converters.
- **Powerful Templating**: Uses [Jinja] for rendering templates with template inheritance, macros, and auto-escaping for security.
- **Built-in Development Server**: Includes a development server and debugger for rapid iteration.
- **RESTful Request Dispatching**: Intuitive request and response handling for building APIs and web applications.
- **Comprehensive Documentation**: Extensive documentation with tutorials, patterns, and API references.

[blueprints]: https://flask.palletsprojects.com/blueprints/
[extensions]: https://flask.palletsprojects.com/extensions/

## Donate

The Pallets organization develops and supports Flask and the libraries
it uses. In order to grow the community of contributors and users, and
allow the maintainers to devote more time to the projects, [please
donate today].

[please donate today]: https://palletsprojects.com/donate

## Links

- Documentation: https://flask.palletsprojects.com/
- Changes: https://flask.palletsprojects.com/page/changes/
- PyPI Releases: https://pypi.org/project/Flask/
- Source Code: https://github.com/pallets/flask/
- Issue Tracker: https://github.com/pallets/flask/issues/
- Chat: https://discord.gg/pallets

## Contributing

See our [detailed contributing documentation][contrib] for many ways to
contribute, including reporting issues, requesting features, asking or answering
questions, and making PRs.

[contrib]: https://palletsprojects.com/contributing/

## License

Flask is licensed under the [BSD-3-Clause license](LICENSE.txt).
