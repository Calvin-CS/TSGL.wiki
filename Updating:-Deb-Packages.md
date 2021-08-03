Currently, the only package that is up to date is the Debian (Focal) package.

It is very easy to update!

1. You need access to the https://github.com/RyanVreeke/TSGL_PPA GitHub repo.

2. Clone the repository.

3. Add your new Debian package created from the ```dpkg-deb -b``` call to the tsgl folder inside the repo.

4. Next, call the update.sh script located in the main repo folder and it will automatically find your package and set everything up.

5. Finally, just push the changes and call the required commands noted in the Debian (Focal) wiki page in Calvin-CS/TSGL repo or follow the steps in the TSGL_PPA repo to install the new package using your own package name.

Note: You could also fork the repo to implement different tests or create a pull request with added packages!