## Installing bleeding-version of astra from source at Utah

You almost never want to do this. This is just for Andy Casey because this kind of information is not written down anywhere!

````
module switch python/3.7.3
git clone git@github.com:sdss/astra.git
cd astra/
pip install -r requirements.txt
python setup.py install --prefix=~/.local
````

And don't forget to set your `~/.pgpass` to avoid `psycopg2.OperationalError` exceptions.

## 2020-11-09
You will also want to add these to your `~/.bash_profile`:

````
module switch python python/3.7.3
module unload sdss_access
module unload tree
module switch sdss_access/master
module switch tree/sdss5.3
````

## 2020-11-10
If you get issues like this:
```
RuntimeError: The NVIDIA driver on your system is too old (found version 10010). Please update your GPU driver by downloading and installing a new version from the URL: http://www.nvidia.com/Download/index.aspx Alternatively, go to: https://pytorch.org to install a PyTorch version that has been compiled with your version of the CUDA driver.
```
 

Then do this:
```
pip install torch==1.3.1+cu100 torchvision==0.4.2+cu100 -f https://download.pytorch.org/whl/torch_stable.html
```