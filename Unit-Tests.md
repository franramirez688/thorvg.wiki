Meson provides tools to measure line coverage along with meson tests and report the results.

Install lcov and GenHtml(https://mesonbuild.com/Unit-tests.html#coverage)

Run Test:

```
meson . build -Dtests=true -Db_coverage=true -Dbindings='capi' -Dloaders='svg','png','jpg','tvg_beta' -Dsavers='tvg_beta'
sudo ninja install test coverage-html -C build
```

Check the result (Last Test: 02/Sep/2021)
![](https://user-images.githubusercontent.com/71131832/131848097-6688978b-cddd-4701-b5d7-cfd7b149cfb3.png)