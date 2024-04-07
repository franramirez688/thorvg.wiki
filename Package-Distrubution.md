## MSYS2
1. fork this repository : https://github.com/msys2/MINGW-packages/tree/master
2. clone the forked repo
3. go into the directory : `cd MINGW-packages`
4. configure a remote repo : `git remote add upstream https://github.com/msys2/MINGW-packages.git`
5. `git fetch upstream`
6. `git merge upstream/master`
7. `git push`
 
Once done, one can update the package. For example if the new version is 0.13.1 :
 
1. git checkout -b thorvg-0.13.1
2. edit `mingw-w64-thorvg/PKGBUILD` :
  a. change the `pkgver` value line 6 with the new version: `pkgver=0.13.1`
  b. update the sha256 sum by running this command : `updpkgsums`
  c. build and install the new package : `makepkg-mingw --cleanbuild --syncdeps --force --install --noconfirm`
  d. test the installed package by running the tools for example
3. if it's good :
  a. `git commit mingw-w64-thorvg/PKGBUILD -m "thorvg; update to 0.13.1"`
  b. `git push`
  c. follow the instructions to push the PR and wait for the msys2 maintainers to do the job