As of Summer 2021, an debian package has been made for TSGL for ease of installation. Packages have been made for the following Ubuntu distros:

* Ubuntu 20.04 (Focal Fossa)
 
If you have one of those distros, you can view this GitHub repository https://github.com/RyanVreeke/TSGL_PPA.

There are two packages that you can install:
* tsgl
* tsgl-examples

Follow the steps provided in the GitHub repo README file or see below:

```
curl -s --compressed "https://RyanVreeke.github.io/TSGL_PPA/tsgl/KEY.gpg" | sudo apt-key add -  
sudo curl -s --compressed -o /etc/apt/sources.list.d/my_list_file.list "https://RyanVreeke.github.io/TSGL_PPA/tsgl/my_list_file.list"  
sudo apt update  
sudo apt install tsgl tsgl-examples
```

TSGL will be installed.

The generic ```Makefile``` for creating programs (as seen in the tutorials, i.e. [[Building Programs]]) is located in the ```genericMakfile``` directory under ```/usr/include/``` when you install the tsgl package.

Go into that directory, and copy over the ```Makefile``` into your project directory in order to start building applications that use TSGL.  