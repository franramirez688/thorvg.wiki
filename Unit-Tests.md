Meson provides tools to measure line coverage along with meson tests and report the results.

Install lcov and GenHtml(https://mesonbuild.com/Unit-tests.html#coverage)

Run Test:

```
$meson . builddir -Dtests=true -Db_coverage=true -Dbindings='capi' -Dloaders='all' -Dsavers='tvg'
$ninja -C builddir install test  //make sure the test is working
$ninja -C builddir install test coverage-html 
```

Check the result:
![shot-2023-05-09_13-54-07](https://user-images.githubusercontent.com/67589014/236962142-d4648bb7-4209-4893-aedb-56cad8c636be.png)
Last Update: 09/May/2023