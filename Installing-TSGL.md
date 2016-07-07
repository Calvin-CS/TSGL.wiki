###Introduction

There are two main ways that you can install TSGL: via a binary package (recommended), or directly from source. 

In essence, the binary packages depend on a laundry list of libraries (which are installed along with the package itself). The same is true when you install from source. 

However, the three main library dependencies are:

* [FreeType](https://www.freetype.org/download.html)

* [GLFW](https://www.glfw.org/download.html)

* [GLEW](https://downloads.sourceforge.net/project/glew/glew/1.12.0/glew-1.12.0.zip)

When installing TSGL using a binary package, the following is true:

* Debian/Ubuntu:

    * The Debian packages install libfreetype6 and libfreetype6-dev. This resolves the FreeType dependency.

    * The Debian package for Ubuntu 14.04 installs libglew1.10 and libglew-dev, while the Debian package for Ubuntu 16.04 installs libglew-dev. This resolves the GLEW dependency.
    
    * A packaged version of the GLFW library is installed along with the TSGL Debian packages. This resolves the GLFW dependency. 
    
    * An OpenGL version check occurs before the packages are installed in order to see if the version is sufficient (>= 3.2). If the version is not sufficient, the packages will not be installed. Should this happen, you can update your graphics drivers by typing the following command: 'sudo ubuntu-drivers autoinstall'. If that does not work, there are plenty of online tutorials which should help you. 

* Fedora/RPM:
    
    * The RPM package installs freetype and freetype-devel. This resolves the FreeType dependency.
    
    * The RPM package installs glew and glew-devel. This resolves the GLEW dependency.
    
    * A packaged version of the GLFW library (named glfwTSGL) is also installed along with TSGL. This resolves the GLFW dependency. 

    * As with the Debian packages, an OpenGL version check occurs before the RPM packages are installed. If the version is less than 3.2, the packages are not installed. Should this happen, there are many online tutorials which will help you to update your graphics drivers (and the OpenGL version). 

As for installing from source, the following is true:

* Debian/Ubuntu:

    * 

* Fedora/RPM:

    * 

When installing TSGL from source, the following is true:

###Install TSGL From Binary Package
Please see the respective page for you OS:

* Linux 
    + [Debian/Ubuntu](https://github.com/Calvin-CS/TSGL/wiki/Debian-%28Aptitude%29)
    + [Fedora/RPM](https://github.com/Calvin-CS/TSGL/wiki/RPM)

* MacOS
    + ***COMING SOON!***

###Install TSGL From Source
