Installation
=====

### Installation/Building Dependencies 

- make
- rpm-build

### Core Dependencies

- CentOS or Ubuntu
- Python 2.4+
- python-configobj
- [Python Psutil](http://code.google.com/p/psutil/) for non linux system metrics

### Unit Test Dependencies 

- [Mock 0.8](http://www.voidspace.org.uk/python/mock/)


Debian Squeeze
====

- apt-get install make pbuilder python-mock python-configobj
- make builddeb
- dpkg -i build/diamond_0.2.0_all.deb
- cp /etc/diamond/diamond.conf.example /etc/diamond/diamond.conf
- edit /etc/diamond/diamond.conf
- /etc/init.d/diamond start
