```bash
#Make a directory named as your project package, e.g. "hello_world":
_proj_name=hello_world
mkdir ~/proj/${_proj_name}
cd ~/proj/${_proj_name}

virtualenv --no-site-packages venv
source venv/bin/activate

#install sapyens package
pip install git+https://github.com/fillest/sapyens.git#egg=sapyens
#or just "pip install sapyens" if you need more stable but older package

#install fresh requirements for your project (versions are not frozen):
pip install -r $(python -c "import imp; print imp.find_module('sapyens')[1]")/requirements_project_fresh.txt

#finally create project files using sapyens scaffold:
$(python -c "import imp; print imp.find_module('sapyens')[1]")/create_project.sh ${_proj_name}

#edit development.ini (your local config), create a database and run your app:
./run development.ini
#(this script uses watchdog package so your app will be auto-restarted when you edit and save your app sources)
```