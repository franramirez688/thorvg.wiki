Meson provides tools to measure line coverage along with meson tests and report the results.

Install lcov and GenHtml(https://mesonbuild.com/Unit-tests.html#coverage)

Run Test:

```
meson . build -Dtests=true -Db_coverage=true -Dbindings='capi' -Dloaders='svg','png','jpg','tvg' -Dsavers='tvg'
sudo ninja install test coverage-html -C build
```

Check the result:
![](https://user-images.githubusercontent.com/71131832/130048812-d9e6e657-e5c9-4c58-bd2d-e4ddead05f6e.png)