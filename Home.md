# `aDiff` output example

[Download example output here.](https://datashare.mpcdf.mpg.de/s/YLkE2ExZa2ZM7fv)

# Developer's wiki!

### pypi

Create a with `~/.pypirc` with the following content:

```bash
[distutils]
index-servers =
  pypi
  pypitest

[pypi]
repository=https://upload.pypi.org/legacy/
username=<your username>
password=<your password>

[pypitest]
repository=https://testpypi.python.org/pypi
username=<your username>
password=<your password>
```

Make sure you have updated the version number in `setup.py`. 

Make a [new release](https://github.com/mpg-age-bioinformatics/AGEpy/releases).

Register and upload to *pypi*:

```bash
python setup.py register -r pypi
python setup.py sdist upload -r pypi
```

Alternative:

```bash
python setup.py sdist
twine upload dist/*
```

## Read the Docs

Edit the respective file in the `docs` folder.

To preview your changes offline:

```bash
cd AGEpy
mkdocs build
cd site 
jekyll serve
```