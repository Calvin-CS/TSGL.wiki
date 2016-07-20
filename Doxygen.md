***NOTE:*** This process is for people who have cloned the repository on Linux/Mac. Windows users may use [Git Bash](https://git-scm.com/download/win), though that has not been tested. 

***NOTE:*** Before updating the Doxygen, please see the [READMEMISC.txt](https://github.com/Calvin-CS/TSGL/blob/master/READMEMISC.txt) file. **You will not be able to update the Doxygen correctly if you fail to read [READMEMISC.txt](https://github.com/Calvin-CS/TSGL/blob/master/READMEMISC.txt) first!**

***BIG NOTE:*** You ***NEED*** doxygen 1.8.6 in order to update the documentation correctly. Previous versions will cause a ***LOT*** of problems.  

In order to provide an API and extensive documentation for the TSGL library, we rely on a tool known as [Doxygen](http://www.stack.nl/~dimitri/doxygen/).

If you need to update our Doxygen pages for whatever reason (you've added a new class, found a typo and fixed it, etc...), follow this process (via terminal or command-line):

1). Navigate into the TSGL root directory (where the Makefile is). 

2). Type "make cleandocs".

3). cd into the "docs" folder.

4). Type "git rm -r html".

5). cd back out of the "docs" folder (cd ..).

6). Type "make docs".

7). cd into the "docs" folder again.

8). Type "git add html".

9). Do a "git commit" inside of the docs folder.

10). Type "git push origin gh-pages".

11). cd back out of the "docs" folder.

12). Do a "git add docs".

13). Do a "git commit".

14). Type "git push origin master". 
