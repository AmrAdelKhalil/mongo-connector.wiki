There are two different versions of Mongo Connector you can install. There is the version on [PyPi](https://pypi.python.org/pypi/mongo-connector) that is available to Python via tools such as [pip](http://www.pip-installer.org/en/latest/) and [setuptools](https://pypi.python.org/pypi/setuptools), and there is the development version availble on [Github](https://github.com/10gen-labs/mongo-connector). In general, we recommend using the version on PyPi, though at the moment this version is **quite** old. Thus, for now _we recommend using the development version_.

### Installation with Pip

This installs the version from PyPi:

    pip install mongo-connector

### Installation from Github

To get the latest development version:

    cd your/installation/directory
    git clone https://github.com/10gen-labs/mongo-connector.git
    cd mongo-connector
    python setup.py install
