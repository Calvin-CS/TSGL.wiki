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

    * Due to the old version of OpenGL for Fedora users (2.0 with the Mesa package and without updating drivers),

      
When installing TSGL from source, the following is true:

###Install TSGL From Binary Package
Please see the respective page for you OS:

* Linux 
    + [Debian/Ubuntu](https://github.com/Calvin-CS/TSGL/wiki/Debian-%28Aptitude%29)
    + [Fedora/RPM](https://github.com/Calvin-CS/TSGL/wiki/RPM)

* MacOS
    + ***COMING SOON!***

###Install TSGL From Source
