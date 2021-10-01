Meson provides tools to measure line coverage along with meson tests and report the results.

Install lcov and GenHtml(https://mesonbuild.com/Unit-tests.html#coverage)

Run Test:

```
meson . build -Dtests=true -Db_coverage=true -Dbindings='capi' -Dloaders='svg, png, jpg, tvg' -Dsavers='tvg'
sudo ninja install test coverage-html -C build
```

Check the result:
![thorvg_lcov](https://user-images.githubusercontent.com/3711518/135581297-33efe43c-058c-43f2-9734-58390c8cf9a4.png)
Last Captured: 01/Oct/2021