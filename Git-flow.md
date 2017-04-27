1. At the start of each sprint we will create a new branch following the naming pattern *sprint-x* where *x* is the sprint number.  The first will be called **sprint-1**.
2. All development for the sprint will be done in the *sprint-x* branch.
2. When the branch is created we will create a pull request to master.
3. Every time code is pushed to the *sprint-x* branch, [ci](https://travis-ci.org/flexion/hud-disaster-data) will run and the application will be deployed to the [dev space on cloud.gov](https://hud-disaster-data-dev.app.cloud.gov/).
4. When work for the sprint is [done](Definition-of-done), the pull request will be merged to flexion/hud-disaster-data/master and the application will be deployed to the [staging space on cloud.gov](https://hud-disaster-data-staging.app.cloud.gov/).
5. When UAT has been performed a pull request will be created against [18F/hud-disaster-data](https://github.com/18F/hud-disaster-data)
6. When the pull request to [18F/hud-disaster-data](https://github.com/18F/hud-disaster-data) has been merged, the application will be deployed to the prod space on cloud.gov