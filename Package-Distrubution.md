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

## vcpkg
1. Fork the vcpkg repo(https://github.com/microsoft/vcpkg) & create a new brunch.
```
$ git clone https://github.com/your-username/vcpkg.git
$ cd vcpkg
$ git checkout -b thorvg-v0.13.1
```
2. Move to the ports/thorvg folder
```
$ cd ports/thorvg
```
3. Modify vcpkg.json and portfile.cmake
> *  In the `vcpkg.json` file, change the `version` value to the new version: `0.13.1`
> ```
> "version": "0.13.1"
> ```
> * In the `portfile.cmake` file, change the `SHA512` value to the new SHA512 
> * Before making changes, I need to know the SHA512 of the branch. 
> ```
> vcpkg install thorvg
> ```
> Then, a hash error occurs as follows
> ```
> 2c0d15d2e572156c307996c76fa4ac3444899e4283e192
> error: Failed to download from mirror set
> error: File does not have the expected hash:
> url: https://github.com/thorvg/thorvg/archive/v0.13.0.tar.gz
> File: C:\Users\rinechran\source\vcpkg\downloads\thorvg-thorvg-v0-256a1d71.13.0.tar.gz.43180.part
> Expected hash: > 256a1d717d088af458729c2eb1a11c47b845206247fb1b93d783c8418fcb3843391e7d821ec97189c72c0d15d2e572156c307996c76fa4ac3444899e4283e193
> Actual hash: > 256a1d717d088af458729c2eb1a11c47b845206247fb1b93d783c8418fcb3843391e7d821ec97189c72c0d15d2e572156c307996c76fa4ac3444899e4283e192
> ```
> In the portfile.cmake, change the SHA512 value in vcpkg_from_github to the actual value.
4. If it's successful,
```
$ git add * 
$ git commit -m "[thorvg] update to 0.13.1"
$ vcpkg x-add-version --all 
$ git add *
$ git commit -m "[thorvg] baseline"
```
5. Follow the instructions to push the PR and wait for the vcpkg maintainers' review.