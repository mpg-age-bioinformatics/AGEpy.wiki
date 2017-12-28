Developer's wiki!

## pypi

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

Make sure you have updated the version number in `setup.py` as well as the pip installation targets in `README.md` as well as in the installation instructions on Read the Docs. 

Make a [new release](https://github.com/mpg-age-bioinformatics/AGEpy/releases).



