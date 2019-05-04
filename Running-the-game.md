This page contains basic installation instructions to run the game. This will get you a copy of the source code which, if you like, you can change locally. This will not allow you to upload changes back and share them. If you want to do that you will need to fork this repository. Instructions can be found [here](https://help.github.com/articles/fork-a-repo).
<p>
This was tested on Linux. In theory it should work on Mac and Windows as well. However I have noticed that Mac has a slightly different approach to OpenGl so it might need some tinkering.

## Install pre-reqs
* **install Python**<br>
   Linux and Mac usually come with python pre-installed. However the Python version that comes with Mac is not compatible with pygame. For Windows you will need to install Python.<br>
   You can find the relevant downloads [here](http://www.python.org). Please grab the 32 bit version (even on a 64 bit system) as pygame releases are only compatible with the 32 bit versions at the moment.<br>
   By running `python -V` you can check which Python version is installed. Note that Warrens is developed on Python 2.7.6, specifically on Python 3 and above it will probably not work.
* **install pygame**<br>
  Installation instructions can be found here: http://www.pygame.org <br>
  For Linux the easiest is to grab the pygame package from your distribution repository. <br>
  For Mac and Windows there are pre-packaged pygame installers on the pygame website. Note that you want to grab the installer that matches your Python version (preferably 2.7)
* **install PyOpenGL**<br>
  These are the Python bindings for OpenGL. You can find them on http://pyopengl.sourceforge.net
  Since you already have Python, installing PyOpenGL is easy, just run the following command:<br>
`pip install PyOpenGL PyOpenGL_accelerate`<br>
  If the pip way does not work, on linux you can try using:<br>
`sudo apt-get install python-opengl`<br>
  Glut files are no longer part of the opengl packages, grab them using:<br>
`sudo apt-get install freeglut3-dev`<br>

* **install Git**<br>
  Depending on your platform you will need to install Git. <br>
  A recent Mac should prompt you for the installation of Git upon using the git command for the first time.<br>
  On a linux distribution you will need to install the git-core package which should be available in your distribution. <br>
  For Windows you can download the latest version of Git [here](http://git-scm.com/download/win). During installation select option "Run Git from the Windows command prompt", you can leave the other options as they are.

## Extra steps on Windows and Mac
* **make sure you have numpy**<br>
  Numpy is a set of mathematical tools for python. These are used to handle most of the matrix calculations required to manage the 3D space in OpenGl. Installing pygame via the package manager on major linux distributions includes pygame. On Windows and Mac you might to do this manually.
`pip install numpy`

<i>Note: On Mac you will need to install X11 from http://xquartz.macosforge.org/landing/ as well.</i>

## Grab a copy of the Warrens code
* open command line and navigate to where you want to install Warrens.
* create a subdirectory called "Warrens", don't go into the subdirectory.
* clone the git repository using the following command:<br>
`git clone https://github.com/Frostlock/Warrens.git`<br>
This will grab a copy of the Warrens source code and place it in the Warrens subdirectory you just created.

## Running Warrens
* Open command line and navigate to the Warrens directory you created above.
* Run the following command:<br>
`python Launcher.py`<br>
  On windows the python installer might not have updated your PATH variable. In this case you can explicitly point to the Python executable. For example on my Windows 8 machine:<br>
`c:\Python27\python.exe Launcher.py`


## Upgrading to the latest Warrens version
Git makes this very easy:
* Open command line and navigate to the Warrens directory in which you cloned a copy of source code.
* Run `git pull` (this will pull in the latest release of Warrens code from GitHub)