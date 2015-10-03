## Requirements

* Python (tested with v2.7)
* Django (tested with v1.6)

  `pip install django==1.6.11`
* Python database driver for your DB of choice (psycopg2, python-mysql,etc)  
* [Geographiclib] (https://pypi.python.org/pypi/geographiclib)

  Install with `pip install geographiclib`  
* [Metar] (http://sourceforge.net/projects/python-metar/)

  Download sources and install with `python setup.py install`
* NumPy 

  `pip install scipy`
* [SciPy] (http://www.scipy.org/)

  Install with `pip install scipy`
* South 

  Install with `pip install south`
* Django Admin Bootstrapped (optional)

  Install with `pip install django-admin-bootstrapped==1.6.3`

  **Make sure you install the 1.6.3 version.** 
  

Most of this packages (except python-metar) comes with all major Linux distributions. 
Try installing them with Apt, Yum, etc.

If you want to create a virtualenv, use the `requirements.txt` file to install all the dependencies.
