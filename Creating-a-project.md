1. Make a directory named as your project package, e.g. `hello_world`:
```bash
mkdir proj/hello_world
cd proj/hello_world

virtualenv --no-site-packages venv
source venv/bin/activate
pip install git+https://github.com/fillest/sapyens.git
#or just "pip install sapyens" if you need more stable but older package


```