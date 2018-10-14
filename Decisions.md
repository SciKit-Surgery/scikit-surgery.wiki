# Actions

Stored as Issues, across multiple software repositories. 

* [Tom Dowrick](https://weisslab.cs.ucl.ac.uk/dashboard/issues?state=opened&utf8=%E2%9C%93&assignee_id=49)
* [Steve Thompson](https://weisslab.cs.ucl.ac.uk/dashboard/issues?state=opened&utf8=%E2%9C%93&assignee_id=75)
* [Matt Clarkson](https://weisslab.cs.ucl.ac.uk/dashboard/issues?assignee_id=12)

# Decisions

| Date | Decision |
| ------ | ---------- |
| 11/10/2018 | Update PythonTemplate, [Issue #4](https://weisslab.cs.ucl.ac.uk/WEISS/SoftwareRepositories/PythonTemplate/issues/4), [Issue #5](https://weisslab.cs.ucl.ac.uk/WEISS/SoftwareRepositories/PythonTemplate/issues/5) |

# Questions

## Naming Convention

So far we have a general preference for packages prefixed with scikit, but looking at [this](https://github.com/pv/scikit-example), it may be incompatible with our [PythonTemplate](https://weisslab.cs.ucl.ac.uk/WEISS/SoftwareRepositories/PythonTemplate). Prefix of weiss or weisskit is good for sponsors, but doesn't tell users what it does. What about
```
* scikit-surgery
* scikit-surgeryalgorithms
* scikit-surgeryvideo
* scikit-surgeryimage
* scikit-surgerytracking
* scikit-surgerytransforms
* scikit-surgeryvisualisation
* scikit-surgerygui
```
or substitute 'cas' or 'igi' for 'surgery'. Then apps can call these as appropriate and be called whatever they like.

## One Package?

Should the list of above packages just be one package with many modules?
