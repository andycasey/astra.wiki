This works:
```
(astra_base) [u6020307@mwm:astra]$ python -c 'from astra.tools.spectrum import SpectrumList; from astra.contrib.apogeenet import StellarParameters'
```

But this fails:
```
(astra_base) [u6020307@mwm:astra]$ python -c 'from astra.contrib.apogeenet import StellarParameters'
[ERROR]: Traceback (most recent call last):
  File "<string>", line 1, in <module>
  File "/uufs/chpc.utah.edu/common/home/sdss50/software/pkg/miniconda/3.8.5_astra/envs/astra_base/lib/python3.9/site-packages/astra-0.2.4.dev0-py3.9.egg/astra/contrib/apogeenet/__init__.py", line 1, in <module>
    from .base import StellarParameters
  File "/uufs/chpc.utah.edu/common/home/sdss50/software/pkg/miniconda/3.8.5_astra/envs/astra_base/lib/python3.9/site-packages/astra-0.2.4.dev0-py3.9.egg/astra/contrib/apogeenet/base.py", line 7, in <module>
    from astra.tools.spectrum import SpectrumList
  File "/uufs/chpc.utah.edu/common/home/sdss50/software/pkg/miniconda/3.8.5_astra/envs/astra_base/lib/python3.9/site-packages/astra-0.2.4.dev0-py3.9.egg/astra/tools/spectrum/__init__.py", line 2, in <module>
    from astra.tools.spectrum.readers import SpectralAxis, Spectrum1D, SpectrumList
  File "/uufs/chpc.utah.edu/common/home/sdss50/software/pkg/miniconda/3.8.5_astra/envs/astra_base/lib/python3.9/site-packages/astra-0.2.4.dev0-py3.9.egg/astra/tools/spectrum/readers.py", line 8, in <module>
    from specutils import SpectralAxis, Spectrum1D, SpectrumList
  File "/uufs/chpc.utah.edu/common/home/sdss50/software/pkg/miniconda/3.8.5_astra/envs/astra_base/lib/python3.9/site-packages/specutils/__init__.py", line 17, in <module>
    from .spectra import *  # noqa
  File "/uufs/chpc.utah.edu/common/home/sdss50/software/pkg/miniconda/3.8.5_astra/envs/astra_base/lib/python3.9/site-packages/specutils/spectra/__init__.py", line 5, in <module>
    from .spectrum1d import *  # noqa
  File "/uufs/chpc.utah.edu/common/home/sdss50/software/pkg/miniconda/3.8.5_astra/envs/astra_base/lib/python3.9/site-packages/specutils/spectra/spectrum1d.py", line 11, in <module>
    from .spectrum_mixin import OneDSpectrumMixin
  File "/uufs/chpc.utah.edu/common/home/sdss50/software/pkg/miniconda/3.8.5_astra/envs/astra_base/lib/python3.9/site-packages/specutils/spectra/spectrum_mixin.py", line 8, in <module>
    from specutils.utils.wcs_utils import gwcs_from_array
  File "/uufs/chpc.utah.edu/common/home/sdss50/software/pkg/miniconda/3.8.5_astra/envs/astra_base/lib/python3.9/site-packages/specutils/utils/wcs_utils.py", line 7, in <module>
    from gwcs import WCS as GWCS
  File "/uufs/chpc.utah.edu/common/home/sdss50/software/pkg/miniconda/3.8.5_astra/envs/astra_base/lib/python3.9/site-packages/gwcs/__init__.py", line 72, in <module>
    from .wcs import *   # noqa
  File "/uufs/chpc.utah.edu/common/home/sdss50/software/pkg/miniconda/3.8.5_astra/envs/astra_base/lib/python3.9/site-packages/gwcs/wcs.py", line 7, in <module>
    from scipy import optimize
  File "/uufs/chpc.utah.edu/common/home/sdss50/software/pkg/miniconda/3.8.5_astra/envs/astra_base/lib/python3.9/site-packages/scipy/optimize/__init__.py", line 413, in <module>
    from ._linprog import linprog, linprog_verbose_callback
  File "/uufs/chpc.utah.edu/common/home/sdss50/software/pkg/miniconda/3.8.5_astra/envs/astra_base/lib/python3.9/site-packages/scipy/optimize/_linprog.py", line 22, in <module>
    from ._linprog_highs import _linprog_highs
  File "/uufs/chpc.utah.edu/common/home/sdss50/software/pkg/miniconda/3.8.5_astra/envs/astra_base/lib/python3.9/site-packages/scipy/optimize/_linprog_highs.py", line 20, in <module>
    from ._highs._highs_wrapper import _highs_wrapper
ImportError: /uufs/chpc.utah.edu/sys/installdir/gcc/9.2.0/lib64/libstdc++.so.6: version `GLIBCXX_3.4.29' not found (required by /uufs/chpc.utah.edu/common/home/sdss50/software/pkg/miniconda/3.8.5_astra/envs/astra_base/lib/python3.9/site-packages/scipy/optimize/_highs/_highs_wrapper.cpython-39-x86_64-linux-gnu.so)
```