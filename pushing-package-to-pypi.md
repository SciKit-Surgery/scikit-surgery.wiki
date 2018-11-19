# Pushing as part of the CI pipeline

**1.** Define PYPI_USER and PYPI_PASS variables for the repository/group, so that they can be accessed through the CI script.

![image](uploads/ad42edb7e6778e80126323bee805eaa1/image.png)

**2.** Add the following to the gitlab-ci.yml file.
```
# Add this at the top of the file
variables:
  PYPI_USER: SECURE
  PYPI_PASS: SECURE
```
and 
```
deploy pip to production:

  stage: deploy
  when: manual
  only:
    - tags
    
  environment:
    name: PyPI
    url: https://pypi.python.org/pypi/scikit-surgeryimage
    
  tags:
    - pip-production
    
  artifacts:
    paths:
    - dist/
    
  script:
    # Install packages required to build/publish
    # remove any previous distribution files
    - pip install wheel twine setuptools
    - rm -rf dist

    # bundle installer
    - python setup.py bdist_wheel

    # Upload to testpypi server
    - twine upload --repository pypi dist/* --username $PYPI_USER --password $PYPI_PASS

```
**3.** tag a release. At the command line:
```
git tag vX.Y.Z
git push origin vX.Y.Z
```
or in Gitlab by going to Repository->Tags on the left hand menu.

**4.** Go to the CI Pipeline and manually start the deploy step.

![image](uploads/17775050bc79cd386631a7cf9c616475/image.png)


## Notes

The way to access the Gitlab variables (PYPI_USER and PYPI_PASS) differs depending on the runner OS (windows is %variable% and linux/mac is $variable) https://weisslab.cs.ucl.ac.uk/help/ci/variables/README#using-the-ci-variables-in-your-job-scripts.

For pure Python projects, it doesn't matter which OS is on the runner that deploys, as it builds a universal wheel. If there are OS specific binaries to be included, there will need to be a separate deploy step for Windows/Mac/Linux.

## Security

The values of the Gitlab variables aren't visible to 'normal' users, only Admins and Repository Maintainers, but by default any user can call the variable in a script.
For extra security, in sckit-surgeryimage they are set as 'Protected Variables', which means that they can only be accessed from Protected Branches (i.e. master) or Protected Tags. I also set it so that only Admins/Maintaners can create tagged releases, or merge to master, which should prevent the unlikely scenario of someone abusing the credentials.



# Manually pushing a package to PyPI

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
