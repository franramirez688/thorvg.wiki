Thorvg runs an automatic build test when a pullrequest occurs.


### Travis-ci build (will deprecate)

[https://travis-ci.org/github/Samsung/thorvg](https://travis-ci.org/github/Samsung/thorvg)

When a pullrequest occurs through travis-ci registered in thorvg's webhooks, execute `{root}/.travis-ci.yml` script.

Travis-ci pulls the docker image where thorvg build environment is setup through dockerhub.

([https://hub.docker.com/r/jsuya/thorvg-ci-setup](https://hub.docker.com/r/jsuya/thorvg-ci-setup))

In addition to the general build, this build script performs examples and tools build together.

If you need to modify the build test or add additional functions, you can modify the script to add it. (`{root}/.travis-ci.yml`)


### Github Action (in preparation)
Thorvg extends build-ci using Github-Action.

[https://github.com/Samsung/thorvg/actions](https://github.com/Samsung/thorvg/actions)

ThorVG's github-action script is located in `{root}/.github/workflows/actions.yml`.

Basically, it performs general build, example build, and unit test build.

<p align="center">
  <img width="800" height="443" src="https://github.com/Samsung/thorvg/blob/master/res/github_action.png">
</p>

Each build is described in the `README.md`.

If you need management, you can edit `{root}/.github/workflows/actions.yml`.