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
python -m unittest --verbose --failfast --catch sapyens.tests
```