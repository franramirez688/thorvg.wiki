Meson provides tools to measure line coverage along with meson tests and report the results.

Install lcov and GenHtml(https://mesonbuild.com/Unit-tests.html#coverage)

Run Test:

```
$meson setup builddir -Dtests=true -Db_coverage=true -Dbindings='capi' -Dloaders='all' -Dsavers='tvg'
$ninja -C builddir install test  //make sure the test is working
$ninja -C builddir install test coverage-html 
```

Check the result:
![image](https://github.com/thorvg/thorvg/assets/3711518/cc8c795c-ceb7-4155-803e-9904bcec531b)
Last Update: 25/Sep/2023