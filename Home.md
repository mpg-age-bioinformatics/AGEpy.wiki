#Developer's wiki!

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



