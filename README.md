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

## Frequently Asked Questions

### What does "micro" mean in microframework?

"Micro" does not mean Flask is limited or that your application must fit in a single file.
It means Flask keeps the core simple and extensible.
Flask won't make many decisions for you, but the decisions it does make are easy to change.
You choose the tools and libraries you want to use.

### Can I use Flask for production applications?

Yes, Flask is production-ready.
However, never use the built-in development server in production.
Use a production WSGI server like [Gunicorn] or [Waitress], and place it behind a reverse proxy like nginx or Apache.

[Gunicorn]: https://gunicorn.org/
[Waitress]: https://docs.pylonsproject.org/projects/waitress/

### Does Flask support async/await?

Yes, since Flask 2.0, routes and other functions can be coroutines.
Flask runs async views in separate threads, not an event loop on the main thread.
For mainly async codebases requiring high concurrency or WebSocket support, consider [Quart], an ASGI reimplementation of Flask.

[Quart]: https://quart.palletsprojects.com/

### How do I add features like database access or authentication?

Flask has a rich ecosystem of extensions that add functionality.
Search [PyPI] for packages tagged with "Framework :: Flask" to find extensions for databases, authentication, APIs, and more.
Popular extensions include Flask-SQLAlchemy, Flask-Login, and Flask-RESTful.

[PyPI]: https://pypi.org/search/?c=Framework+%3A%3A+Flask

### How should I structure my Flask application?

Small applications can use a single module.
For larger applications, use the application factory pattern with `create_app()` and organize code with [Blueprints].
This makes testing easier and allows multiple application instances.

[Blueprints]: https://flask.palletsprojects.com/blueprints/

### When should I choose Flask over other frameworks?

Choose Flask when you want flexibility in choosing your own tools and libraries.
It's ideal for projects where you want control over components.
For applications needing built-in admin interfaces and ORMs, consider Django.
For async-first applications, consider FastAPI or Quart.

## Donate

The Pallets organization develops and supports Flask and the libraries
it uses. In order to grow the community of contributors and users, and
allow the maintainers to devote more time to the projects, [please
donate today].

[please donate today]: https://palletsprojects.com/donate

## Contributing

See our [detailed contributing documentation][contrib] for many ways to
contribute, including reporting issues, requesting features, asking or answering
questions, and making PRs.

[contrib]: https://palletsprojects.com/contributing/
