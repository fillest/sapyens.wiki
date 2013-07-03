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
pip install pyramid mock wtforms sqlalchemy
```

Run:
```bash
python -m unittest --verbose --failfast --catch sapyens.tests
```