Meson provides tools to measure line coverage along with meson tests and report the results.

Install lcov and GenHtml(https://mesonbuild.com/Unit-tests.html#coverage)

Run Test:

```
meson . build -Dtests=true -Db_coverage=true -Dbindings='capi' -Dloaders='all' -Dsavers='tvg'
sudo ninja install test coverage-html -C build
```

Check the result:
![shot-2021-11-02_13-54-07](https://user-images.githubusercontent.com/3711518/139789097-24329b4b-a748-48d2-be6c-7001b4016420.jpg)
Last Update: 02/Nov/2021 (ThorVG v0.6)