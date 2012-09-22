##About
**sapyens.migrate** is for plain SQL migration. No fragile magic, just files with SQL code and a table in a database with records of migrations that have been already applied. Particularly handy with [reflection](http://docs.sqlalchemy.org/en/rel_0_7/orm/extensions/declarative.html#using-reflection-with-declarative) for ORM boilerplate minimization.

##Setup
1. `cd` to you project
1. Add entry point to setup.py:
```python
setup(name = 'mypackage',
    #...
    entry_points = """
        #...
        [console_scripts]
            migrate = sapyens.migrate:run
    """,
```
1. Create migration dir, e.g. `mypackage/data/migrations`
1. Update your config:
```ini
[app:main]
#...
sapyens.migrate.dir_path = mypackage/data/migrations
#sapyens.migrate.table_name = some_name #if you want to change default name 'migrations'
```
1. Make the script available as "migrate" in environment:
```bash
pip install -e .
```

##Usage
1. Create some cool migration, e.g. `mypackage/data/migrations/0001_init.sql`
1. Run `migrate dev.ini` (pass your config). You should see something like:
```
(venv)f@host:~/proj/mypackage$ migrate dev.ini
2012-09-13 02:30:12,853 INFO  [sapyens.migrate][MainThread] Creating migration table 'migrations'
2012-09-13 02:30:13,009 INFO  [sapyens.migrate][MainThread] Applying migration mypackage/data/migrations/0001_init.sql
```
1. Script detects the order by sorting file names, so increment number: `0002_blah.sql`. You may use `--create-next` (or `-cn` shortcut) to automate file creation:
```
(venv)f@host:~/proj/mypackage$ migrate dev.ini -cn "change some table"
2012-09-18 00:40:35,997 INFO  [sapyens.migrate][MainThread] Creating file mypackage/data/migrations/0002_change_some_table.sql
```
1. During development you may make actual changes in [pgAdmin](http://www.pgadmin.org/) first and then dump generated SQL to a file, so on next `migrate` you will get an error. To "mark" such migration as already applied, you can force migration record creation without actually applying its content (with `--force-write` or `-fw`):
```bash
#you can use index
migrate dev.ini -fw 1 2
#or path
migrate dev.ini -fw mypackage/data/migrations/0001_init.sql mypackage/data/migrations/0002_blah.sql
```

## Logging
**sapyens.migrate** uses standard Python logging. During local development you may keep your Pyramid root logger with INFO level, but in production you may want to switch it to WARN, so to see migration messages during deploy you can modify your config accordingly:
```ini
[loggers]
keys = root, mypackage, sqlalchemy, migrate
[logger_migrate]
level = INFO
handlers = 
qualname = sapyens.migrate
```