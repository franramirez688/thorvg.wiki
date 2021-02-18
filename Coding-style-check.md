ThorVG provides a checker that can check coding style using [cpplint](https://github.com/cpplint/cpplint).

When pullrequest is created, `.github/workflows/actions_cpplint.yml` executes the script that checking coding style of the commit created using github-action.

`.github/workflows/cpp_lint_check.sh` script checks coding style of the files included in pullrequest using cpplint.

Cpplint options in use

* whitespace/parens
* whitespace/indent
* whitespace/end_of_line
* whitespace/blank_line

Github-action notifies the result of check as a comment. Contributors can refer to these results to further improve their own commits.

If you want to add more options or change the behavior, you can manage it by editing the script.

### Example

[code change example]

![](https://user-images.githubusercontent.com/7413838/104406457-ae2a4200-55a2-11eb-857a-601772863dee.png)

[bot's review]

![](https://user-images.githubusercontent.com/7413838/104406509-cef29780-55a2-11eb-80b6-d4e6c11de99a.png)

[No problem case]

![](https://user-images.githubusercontent.com/7413838/104406581-f184b080-55a2-11eb-8927-ab35c3d21458.png)
