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
pip install torch==1.5.1 torchvision==0.6.1
```

(You want `torch` > 1.5 as there were big changes in how models were saved)

And add the following to your `~/.bash_profile`:

```
export CUDA_VISIBLE_DEVICES=""
```

## 2020-11-17
Trying:

This seems to have worked:

```
pip install torch==1.7.0+cpu torchvision==0.8.1+cpu torchaudio==0.7.0 -f https://download.pytorch.org/whl/torch_stable.html
```

+/- with `CUDA_VISIBLE_DEVICES`

## 2021-01-01

My 2021 is already spent fucking trying to fix installation bullshit issues that I don't have write permission to fix. Fucking utah systems! Break it on you but sit and wait for them to fix it.

If you're using the mwm 3.8.5 then remove any other instances of torch and just fuckin
``pip install torch`` the fucker


## To install shit via conda at utah
(Of course: none of this is written down anywhere, because why would it ever need to be)

I think you need to first become "sdssunit".  To do that:
sudo su - sdssunit
then type in your normal password.

The retry the conda install or pip install
You might at some point be asked for the password to sdssunit's ssh key which is just the common sdss5 password.

Then `ml <env_name>`
then try to install shit

