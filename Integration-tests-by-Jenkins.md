## Overview
IIS integration tests are run nightly on `iis-ci-test` cluster using `master` branch. Running tests from other branches is not feasible due to the time integration tests take. For development runs integration tests can be manually triggered using specific branch as Jenkins job parameter. The following article describes the configuration of a Jenkins job for running integration tests.

NOTE: this description is valid as of Jenkins version `Jenkins ver. 2.107.2` and should be revised at Jenkins update. 

## Build configuration for IIS
To build IIS we should have a managed file with configuration of Jenkins tools for maven and JDK.

1. Create a managed file of type `Custom file`.
1. Populate the file with the following properties: 
  * `MAVEN_VERSION="<maven tool version>"` - the name of maven tool as configured in Jenkins
  * `JDK_VERSION="<jdk tool version>"` - the name of JDK tool as configured in Jenkins  

### Jenkins credentials setup
To run integration tests we should have an active user account on the test cluster gateway machine. User should be configured to login without providing the password, that is using SSH public key passwordless login. We should also be able to access user's private key.

1. Create credentials entry for the user. The type of the entry should be `SSH Username with private key`. The credentials should be scoped at a level accessible for project's build configuration i.e. system or project. 
1. Setup passwordless login to cluster gateway machine using SSH public key.

### Jenkins job setup
1. Create new Jenkins build configuration using `Pipeline` template. In `General` settings select `This project is parameterized` and add a string parameter that will point to the repo branch that will be used to checkout the code and run integration tests. Set `master` as the default value.
1. In `Build Triggers` set to build the job periodically and enter this pattern as schedule: `H H(0-3) * * 2-6`. This will run integration tests on week days only, excluding weekends.
1. In `Pipeline` set definition as `Pipeline script from SCM` and provide IIS repository URL. In `Branches to build` enter this pattern as the branch specifier `origin/${featureBranch}`, where `featureBranch` is the name of the parameter pointing to the branch that will be used for running integration tests. As `Script Path` set the path to Jenkinsfile within the repository: `jenkins/it/Jenkinsfile`.  