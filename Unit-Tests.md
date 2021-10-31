Meson provides tools to measure line coverage along with meson tests and report the results.

Install lcov and GenHtml(https://mesonbuild.com/Unit-tests.html#coverage)

Run Test:

```
meson . build -Dtests=true -Db_coverage=true -Dbindings='capi' -Dloaders='all' -Dsavers='tvg'
sudo ninja install test coverage-html -C build
```

Check the result:
![lcov](https://user-images.githubusercontent.com/67589014/139603187-550bd2ca-8d48-4257-9fa9-d0ecd29b92b5.PNG)
Last Update: 31/Oct/2021