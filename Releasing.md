```bash
grep version setup.py && git tag | tail -1
git log --decorate --all --oneline --graph `git tag | tail -1`..HEAD

#edit changelog
date --rfc-3339=date

python setup.py sdist register upload

git tag v.<current version from setup.py>
#increment verion in setup.py
git diff
git add setup.py && git commit -m "update version"
git push --tags
```