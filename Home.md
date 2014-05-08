**[[Docs]]**

***

### Development
[[Releasing]]

### Testing
Setup:
```
virtualenv venv
. venv/bin/activate
pip install -e .
pip install pyramid mock wtforms sqlalchemy psycopg2
```

Run:
```bash
python -m unittest discover -v --failfast --catch -s src/sapyens/tests/ -p '*.py'
```