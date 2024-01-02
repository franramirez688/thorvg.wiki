Meson provides tools to measure line coverage along with meson tests and report the results.

Install lcov and GenHtml(https://mesonbuild.com/Unit-tests.html#coverage)

Run Test:

```
$meson setup builddir -Dtests=true -Db_coverage=true -Dbindings=capi -Dloaders=all -Dsavers=all
$ninja -C builddir install test  //make sure the test is working
$ninja -C builddir install test coverage-html 
```

Check the result:
![image](https://github.com/thorvg/thorvg/assets/3711518/b96a2fb3-ee1b-4740-b62e-445056ae977d)
Last Update: 02/Jan/2024