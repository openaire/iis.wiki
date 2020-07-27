## Overview
IIS integration tests are run nightly on `iis-ci-test` cluster using `master` branch. Running tests from other branches is not feasible due to the time integration tests take. For development runs integration tests can be manually triggered using specific branch as Jenkins job parameter. The following article describes the configuration of a Jenkins job for running integration tests.

NOTE: this description is valid as of Jenkins version `Jenkins ver. 2.107.2` and should be revised at Jenkins update. 

### Jenkins setup
1. Create new Jenkins build configuration using `Pipeline` template. In `General` settings select `This project is parameterized` and add a string parameter that will point to the repo branch that will be used to checkout the code and run integration tests. Set `master` as the default value.
1. In `Build Triggers` set to build the job periodically and enter this pattern as schedule: `H H(0-3) * * 2-6`. This will run integration tests on week days only, excluding weekends.
1. In `Pipeline` set definition as `Pipeline script from SCM` and provide IIS repository URL. In `Branches to build` enter this pattern as the branch specifier `origin/${featureBranch}`, where `featureBranch` is the name of the parameter pointing to the branch that will be used for running integration tests. As `Script Path` set the path to Jenkinsfile within the repository: `jenkins/it/Jenkinsfile`.  