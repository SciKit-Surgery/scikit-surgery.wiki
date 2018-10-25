# Naming and Package Conventions

We decided on __scikit-surgery__ as the main Project name (_`pip install skicit-surgery`_ at command line) . Convention dicates that the python package is then called __sksurgery__ (_`import sksurgery`_ in a python script).

Different packages will be created, to minimise unncessary dependencies on other Python packages. Some inital thoughts were:

|                  Package                  	|                                                                                  Description                                                                                  	|
|:-----------------------------------------:	|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------:	|
|     scikit-surgery-core/sksurgerycore     	| algorithms, data structures etc. Only depends on the core scikit packages as defined on https://www.scipy.org/scikits.html (numpy, scipy, matplotlib, pandas, ipython, sympy) 	|
|    scikit-surgery-image/sksurgeryimage    	|                                                                 Image & video capture/processing using OpenCV                                                                 	|
| scikit-surgery-visualisation/sksurgeryvis 	|                                                                      Visualisation using VTK/OpenGL etc.                                                                      	|
|      scikit-surgery-gui/sksurgerygui      	|                                                                             GUI elements using qt                                                                             	|
|  scikit-surgery-atracsys/sksurgeratracsys 	|                       Interface to tracker (Atracsys in this case - similar naming convention for other hardware). Likely to have dependency on external C/C++ code                      	|


Other than a dependency of scikit-surgery-core, packages can be used standalone. For convenience, we can also make a master ```scikit-surgery/sksurgery``` package, that simply installs the latest versions of all the other packages.

For packages which have dependencies on existing C/C++ libraries, there seem to be a range of solutions, depending on the complexity of the code being wrapped:

https://intermediate-and-advanced-software-carpentry.readthedocs.io/en/latest/c++-wrapping.html

Some of the notes from the discussion are archived [here](DiscussionNamingConvention).

