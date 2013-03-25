```
git tag v.<current version from setup.py>  #grep version setup.py
python setup.py sdist register upload
#increment verion in setup.py
#commit
git push --tags
```