## Overview
Jenkins and GitHub integration allows to build branches and pull requests at git push and attach build status to commits.

Note: this description is valid only for current jenkins installation and must be revised at jenkins update.  

## GitHub side
1. Create a new worker user in GitHub. This user will be used for checking out repositories and pushing commit's build status to GitHub.
1. Generate a Personal Access Token for worker user with `repo:status` access scope. 
1. Add worker user as a collaborator in project settings with `Admin` permission level.  
1. Make sure that there is a `Jenkinfile` checked in the project. This file will be used to create a build configuration in Jenkins and can contain any configuration settings valid for specific Jenkins installation. 

## Jenkins side
1. Create a credential entry of type/kind: `Username with password` with worker user as username and worker user's personal access token as password. The credentials should be scoped at a level accessible for project's build configuration i.e. system or project. The type/kind of credentials is forced by `GitHub Branch Source Plugin` for Jenkins which supports only this type/kind of credentials.
1. Create a new Jenkins build configuration using `Multibranch Pipeline` template. Use the new credentials for checking out project's source code while using `GitHub` as branch source in configuration.