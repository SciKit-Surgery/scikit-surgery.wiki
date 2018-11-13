1. Create a ~./pypirc file specifying the distribution servers and login information e.g.:
```
[distutils]
index-servers=
    testpypi
    pypi
 
[testpypi]
repository = https://test.pypi.org/legacy/
username = weiss_ucl
password = *********
 
[pypi]
username = weiss_ucl
password = *********
```

2. Update any dependencies in _setup.py_ e.g.:
```
    install_requires=[
        'six>=1.10',
        'numpy>1.11',
        'pillow'
        ]
```

3. Make sure any changes in the repository and committed.
4. Tag the version number with git. Versioneer will then use this to update the relevant bits in setup.py:

```
git tag vX.Y.Z
```

5. Install python packages needed for building/distributing:
```
pip install twine wheel setuptools
```

6. Build a source distribution and a wheel of the project. I will use scikit-surgery as the example package name:

```
rm -rf build
python setup.py sdist bdist_wheel
```
This will create .whl and .tar.gz files in the *dist* folder.

If there are any uncommitted changes in the repo, the built files will be appended with *.dirty* and we won't be able to push to PyPI.

**Note** - the generated .whl file is called scikit_surgery (with an underscore), but the tar.gz is scikit-surgery (with a hyphen). Not sure why this happens, but it took me a while to notice.

7. Optional - push to PyPI test server

```
twine upload -r testpypi dist/scikit*
```
I have used scikit* to make both _scikit_surgery.whl_ and _scikit-surgery.tar.gz_ are uploaded. 
 If successful, it should be possible to retrieve the package using:

```
pip install -i https://testpypi.python.org/pypi scikit-surgery
```

However, in the case of scikit-surgery, this actually fails, as the installation process tries to satisfy the dependencies in setup.py by looking for an appropriate version on the testpypi server, rather than on the 'proper' PyPI server, which fails for numpy. As such, I don't see that much benefit in pushing to the test server first, but it could be useful in some situations.

8. Push to PyPI:

```
twine upload -r pypi dist/scikit*
```

9. Check it worked:
```
pip install scikit-surgery
```
