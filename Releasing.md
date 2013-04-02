```bash
grep version setup.py && git tag | tail -1
git log --decorate --all --oneline --graph `git tag | tail -1`..HEAD
#edit changelog

git tag v.<current version from setup.py>
python setup.py sdist register upload
#increment verion in setup.py
#commit
git push --tags
```