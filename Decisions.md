# Actions

Stored as Issues, across multiple software repositories. 

* [Tom Dowrick](https://weisslab.cs.ucl.ac.uk/dashboard/issues?state=opened&utf8=%E2%9C%93&assignee_id=49)
* [Steve Thompson](https://weisslab.cs.ucl.ac.uk/dashboard/issues?state=opened&utf8=%E2%9C%93&assignee_id=75)
* [Matt Clarkson](https://weisslab.cs.ucl.ac.uk/dashboard/issues?assignee_id=12)

# Decisions

| Date | Decision |
| ------ | ---------- |
| 11/10/2018 | Update PythonTemplate, [Issue #4](https://weisslab.cs.ucl.ac.uk/WEISS/SoftwareRepositories/PythonTemplate/issues/4), [Issue #5](https://weisslab.cs.ucl.ac.uk/WEISS/SoftwareRepositories/PythonTemplate/issues/5) |
| 18/10/2018 | Decided on naming and package conventions [See here](naming-convention) |
| 8/11/2018 | Use ReadTheDocs format, and publish, Issue #19 in this project, implemented into [PythonTemplate as issue 21](https://weisslab.cs.ucl.ac.uk/WEISS/SoftwareRepositories/PythonTemplate/issues/21). |
| 15/11/2018 | We now have 5 libraries that are broadly ready for wider release. <br/> PythonTemplate<br/>scikit-surgery<br/>scikit-surgerycore<br/>scikit-surgeryimage<br/>scikit-surgeryvideolag<br/>These should be published to Pypi and publisised internally (via slack). So add the pypi bit to the ci script, and create a subgroup on weisslab to contain SNAPPY packages that are ready. | 
| 15/11/2018 | Configuration control, agreed we will probably need a configuration manager in the future, but not to start on this yet. Update: Implemented for SmartLiver, issue 3 in scikit-surgerycore., reads .json. | 
| 29/11/2018 | Use VTK for all overlays (text/shapes etc) rather than OpenCV |
| 3/12/2018 | Still use semantic versioning, even during early days, likely to end up with large minor version number before first milestone release |
| 11/12/2018 | Decided we MUST use "Issue #<issue number>" in commit message |
| 11/12/2018 | Decided, multiple small apps in a project is better than multiple projects each containing one app. <br/>scikit-surgeryvideolag now obsolete, use scikit-surgeryvideoutils instead. |
| 17/1/2019 | Decided. Tom refactoring Ardavin to use SNAPPY. Mian, move towards re-working BARD. Steve working on first tutorial to spread the news on PythonTemplate and SNAPPY |
| 24/1/2019 | [CMakeCatchTemplate](https://github.com/MattClarkson/CMakeCatchTemplate) now on [PyPI](https://pypi.org/project/CMakeCatchTemplatePython/), for Windows, Linux and Mac wheels in C++ | 
| 7/2/2019 | Decided that rather than install runners on Mock OR machines, we would have user accounts dedicated to each research group, who can then install/deploy as necessary. When a better use case becomes clear we can think again. |
| 29/03/2019 | Having multiple classes in a single file/module is acceptable for Python projects. Any C++ code should stick to 1 class per file. |

# Questions
