## Overview

This page describes the configuration of a Jenkins job performing IIS deployment.

NOTE: this description is valid as of Jenkins version `Jenkins ver. 2.107.2` and should be revised at Jenkins update.

## Build configuration for IIS
To build IIS we should have a managed file with configuration of Jenkins tools for maven and JDK.

1. Create a managed file of type `Custom file`.
1. Populate the file with the following properties: 
  * `MAVEN_VERSION="<maven tool version>"` - the name of maven tool as configured in Jenkins
  * `JDK_VERSION="<jdk tool version>"` - the name of JDK tool as configured in Jenkins  

## Jenkins credentials setup
To deploy IIS we should have an active user account on the cluster gateway machine. User should be configured to login without providing the password, that is using SSH public key passwordless login. We should also be able to access user's private key.

1. Create credentials entry for the user. The type of the entry should be `SSH Username with private key`. The credentials should be scoped at a level accessible for project's build configuration i.e. system or project. 
1. Setup passwordless login to cluster gateway machine using SSH public key.

## Jenkins job setup
Jenkins job configuration is based on deployment `Jenkinsfile` which is responsible for building, unit testing and deploying IIS to HDFS deployment location.

1. Create new Jenkins build configuration using `Pipeline` template. In `General` settings select `This project is parameterized` and add a string parameter that will point to the repo branch that will be used to checkout the code to be deployed to HDFS. Set `master` as the default value.
1. In `Pipeline` set definition as `Pipeline script from SCM` and provide IIS repository URL. In `Branches to build` enter this pattern as the branch specifier `origin/${featureBranch}`, where `featureBranch` is the name of the parameter pointing to the branch that will be used for deploying the code. As `Script Path` set the path to Jenkinsfile within the repository: `jenkins/deploy/Jenkinsfile`.  