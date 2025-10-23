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

## Donate

The Pallets organization develops and supports Flask and the libraries
it uses. In order to grow the community of contributors and users, and
allow the maintainers to devote more time to the projects, [please
donate today].

[please donate today]: https://palletsprojects.com/donate

## Frequently Asked Questions

### Is Flask suitable for large applications?

Yes. "Micro" means Flask keeps the core simple but extensible, not that
your application must be small. Flask is designed to scale up to complex
applications. It doesn't include things like database abstraction or form
validation by default, but supports extensions that add such functionality.
This gives you the flexibility to choose the tools that work best for your
project.

### When should I use Flask vs other frameworks?

Use Flask when you want flexibility and control over your application's
architecture. Flask is ideal when you prefer to select your own components
rather than use a full-stack framework with many built-in features. If you
need a batteries-included framework with an ORM, admin interface, and
opinionated structure, consider Django. For async-first applications or
WebSocket support, consider Quart or FastAPI.

### How do I deploy Flask to production?

Never use `flask run` in production. The development server is not designed
to be secure, stable, or efficient. Use a production WSGI server such as
Gunicorn (Linux), Waitress (Windows), or uWSGI. It's also recommended to
use a reverse proxy like Nginx or Apache in front of your WSGI server.
Popular hosting options include PythonAnywhere, Google Cloud Run, AWS
Elastic Beanstalk, and Microsoft Azure.

### Do I need to learn WSGI, Werkzeug, and Jinja?

Not to get started. Flask abstracts these underlying libraries so you can
build applications without deep knowledge of them. However, understanding
the basics can help you use Flask more effectively. WSGI is the Python web
server standard, Werkzeug provides request/response handling, and Jinja is
the templating engine.

### Where can I find Flask extensions?

Search [PyPI] for packages tagged with "Framework :: Flask". Extensions
typically follow the naming pattern "Flask-Something" and use the
`init_app()` pattern. Popular extensions include Flask-SQLAlchemy
(database), Flask-WTF (forms), and Flask-Login (authentication). The
Flask community maintains many extensions for common functionality.

[PyPI]: https://pypi.org/search/?c=Framework+%3A%3A+Flask

### Does Flask support async/await?

Yes, Flask 2.0+ supports async views, error handlers, and other functions.
However, Flask is WSGI-based (synchronous by default), so async functions
still run in a single worker thread per request. Async support is useful
for concurrent I/O-bound tasks but doesn't inherently make your application
faster. For async-first applications, consider Quart, which reimplements
Flask's API using ASGI.

## Contributing

See our [detailed contributing documentation][contrib] for many ways to
contribute, including reporting issues, requesting features, asking or answering
questions, and making PRs.

[contrib]: https://palletsprojects.com/contributing/
