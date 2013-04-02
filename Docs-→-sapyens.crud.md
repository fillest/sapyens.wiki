### Admin index
in `__init__.py`:
```python
import sapyens.crud
#...
def main (global_config, **settings):
    #...
    config.add_route('admin', '/admin')
    config.add_view(sapyens.crud.IndexView(), renderer = 'sapyens.crud:templates/admin/index.mako', route_name = 'admin') #, permission = 'admin'
```