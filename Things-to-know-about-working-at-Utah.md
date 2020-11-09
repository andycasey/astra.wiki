
Installing bleeding-version of |astra| from source at Utah
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

You almost never want to do this. This is just for Andy Casey because this kind of information is not written down anywhere!

```
module switch python/3.7.3
git clone git@github.com:sdss/astra.git
cd astra/
pip install -r requirements.txt
python setup.py install --prefix=~/.local
```

And don't forget to set your `~/.pgpass` to avoid `psycopg2.OperationalError` exceptions.

## 2020-11-10
You will also want to add these to your `~/.bash_profile`::

```
module switch python python/3.7.3
module unload sdss_access
module unload tree
module switch sdss_access/master
module switch tree/sdss5.3
```