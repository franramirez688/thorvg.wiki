## MSYS2
1. Fork the MINGW repo(https://github.com/msys2/MINGW-packages/tree/master) & make the repo up to date.
```
$ git remote add upstream https://github.com/msys2/MINGW-packages.git
$ git fetch upstream
$ git merge upstream/master
$ git push
```
2. Once done, one can update the thorvg package. For example, if the new thorvg version is 0.13.1.
```
$ git checkout -b thorvg-v0.13.1
```
3. Edit `mingw-w64-thorvg/PKGBUILD`:
> * Change the `pkgver` value line 6 with the new version: `pkgver=0.13.1`.
> * Update the sha256 sum by running this command:
> ```
> $ updpkgsums
> ```
> * Build and install the new package. 
> ```
> $ makepkg-mingw --cleanbuild --syncdeps --force --install --noconfirm
> ```
> * Test the installed package by running the tools for example.

4. If it's successful,
```
$ git commit mingw-w64-thorvg/PKGBUILD -m "thorvg; update to 0.13.1"
$ git push
```
5. Follow the instructions to push the PR and wait for the MSYS2 maintainers' review.