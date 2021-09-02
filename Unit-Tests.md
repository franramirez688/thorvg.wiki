Meson provides tools to measure line coverage along with meson tests and report the results.

Install lcov and GenHtml(https://mesonbuild.com/Unit-tests.html#coverage)

Run Test:

```
meson . build -Dtests=true -Db_coverage=true -Dbindings='capi' -Dloaders='svg','png','jpg','tvg_beta' -Dsavers='tvg_beta'
sudo ninja install test coverage-html -C build
```

Check the result:
![](https://user-images.githubusercontent.com/67589014/131682338-ebdd486b-d4d7-4e6b-97be-59bafd780c7a.PNG)