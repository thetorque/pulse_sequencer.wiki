This page describe an installation process to get the Pulser up and running.

We will describe an installation procedure for a Windows 8.1 machine.

There is an installation log when I setup a new computer at [this page](https://github.com/thetorque/LatticeUmi/wiki/Installation-of-LabRad-on-a-Windows-8.1-computer), but here we will weed out any unnecessary steps and make a minimal setup to start using Pulser right away.

1. Install python 2.7.9 for windows [here](https://www.python.org/downloads/release/python-279/).

2. Set Windows environmental variables. Add C:\Python27 and C:\Python27\Scripts to the PATH variable.

3. Open a command prompt. Try typing "python" and then it should run Python command line tool successfully.

4. Install [Zope](https://pypi.python.org/pypi/zope.interface/4.1.2) and [Twisted](https://pypi.python.org/pypi/Twisted). When I installed them, I chose the 32-bit version and they both ran fine.

5. Download and install [PyLabRAD](http://sourceforge.net/projects/pylabrad/files/pylabrad/).

6. Install [TortoiseSVN](http://tortoisesvn.net/downloads.html) for checking out some SVN software. MAKE SURE TO CHECK THE COMMANDLINE OPTION!!

7. 