How to install Python modules in Cygwin?

While installing cygwin, make sure you install the python/python-setuptools from the list. This will install "easy_install" package. Once you have easy_install, you can use it to install pip. Type the following command:
$ easy_install-a.b pip
You must replace a.b with your python version which can be 2.7 or 3.4 or whatever else. Now you can use pip to install the module you want. For example, To install the latest version of "SomeProject":
$ pip install 'SomeProject'
To install a specific version:
$ pip install 'SomeProject==1.4'
To install greater than or equal to one version and less than another:
$ pip install 'SomeProject>=1,<2'




Shared memory support

Shared memory is needed by the MIT-SHM and XFree86-BigFont extensions, which may provide better performance for local applications which use large images or fonts and are written to use those extensions.

In Cygwin, XSI shared memory is provided by the cygserver Windows service. To install cygserver run the cygserver-config script to install the service, and then reboot or use cygrunsrv -S cygserver to start the service.
