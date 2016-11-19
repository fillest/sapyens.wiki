# Documentation

_Documentation is currently under (very slow) construction. If you want me to accelerate it, please don't hesitate to [open an isssue](https://github.com/fillest/sapyens/issues/new) about which topic are you particularly interested in._

Sapyens offers a [Pyramid scaffold](http://docs.pylonsproject.org/projects/pyramid/en/latest/glossary.html#term-scaffold) for creating projects:
* [[Creating a project using Sapyens scaffold]]

Other topics:
* [[Docs → sapyens.crud]]
* [[Docs → sapyens.migrate]]


## Development

[[Releasing]]

### Testing
```bash
virtualenv --no-site-packages venv
source venv/bin/activate
pip install -e .
pip install pyramid mock wtforms sqlalchemy psycopg2

python -m unittest discover -v --failfast --catch -s src/sapyens/tests/ -p '*.py'
```