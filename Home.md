**PyFit** is a [Cython](http://cython.readthedocs.io/en/latest/index.html) library of exercise physiology and healthcare equations for transforming basic health data into insights at scale.  PyFit compiles bodybuilding competition formulas, aerobic performance models, and body composition equations with a holistic approach to health, giving developers back their time and the freedom to develop the application they envision.

## Resources
- [Website](https://dpfens.github.io/PyFit)
- [Home](https://github.com/dpfens/PyFit/wiki)
- [Enums](https://github.com/dpfens/PyFit/wiki/Enums)
- [Balance](https://github.com/dpfens/PyFit/wiki/Balance)
- [Cardio](https://github.com/dpfens/PyFit/wiki/Cardio)
- [Composition](https://github.com/dpfens/PyFit/wiki/Composition)
- [Convert](https://github.com/dpfens/PyFit/wiki/Convert)
- [METs](https://github.com/dpfens/PyFit/wiki/Mets)
- [Model](https://github.com/dpfens/PyFit/wiki/Model)
- [Sport](https://github.com/dpfens/PyFit/wiki/Sport)
- [Strength](https://github.com/dpfens/PyFit/wiki/Strength)
- [Test Protocols](https://github.com/dpfens/PyFit/wiki/Test Protocols)
- [API Reference](https://github.com/dpfens/PyFit/wiki/API)
- [Equations](https://github.com/dpfens/PyFit/wiki/Equations)

## Installing
PyFit is written using functions found in the `libc.math` Cython library.  PyFit requires that the operating system has Cython and/or a C compiler (`gcc`) to compile the C code into shared library files(in Unix-based systems) or dll files (in Windows) to be used by Python.

To install, download the [latest release](https://github.com/dpfens/PyFit/archive/v2.0.zip).  Install the library using the `setup.py` script:
```
python setup.py install
```

## Local Install
To install to a local directory, use the `--inplace` switch when installing:
```
python setup.py install --inplace
```

## Cython Importing
To leverage PyFit from Cython, developers can use Cython's `cimport` to statically type Cython code. The root PyFit module has a `get_include` function that returns the parent directory of the PyFit library.  `pyfit.get_include()` should be used in the `include_dirs` argument in `setup.py` files for developer's own libraries.  Example:

```
# example.pyx (cython file)

# use code in pyfit.strength module
from pyfit cimport strength
# use pyfit code from cython
...
```

```
# in setup.py file
from distutils.core import setup
from Cython.Build import cythonize
import pyfit
...
setup(
    name='mylibrary',
    ext_modules = cythonize([
            "example.pyx",
    include_dirs = [pyfit.get_include()]
...
)
```
For a full tutorial on how to build a library in Cython, go to the Cython [documentation](http://docs.cython.org/en/latest/index.html)

## Testing
To unit test the calculations of PyFit, run the python `distutils` test:
```
python setup.py test
```

## Support
Please raise potential bugs on [Github](https://github.com/dpfens/PyFit/issues).
