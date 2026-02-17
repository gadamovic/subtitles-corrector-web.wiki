# Steps to release a new version of the app

1. ## Execute prepare minor release workflow
This workflow is executed manually and its purpose is to bump the Maven minor version by one, commit git tag with that version and prepare the project for the next development cycle. 
* Steps **Checkout repository** and **Set up JDK** checkout the code on the runner and prepare java environment
* **Configure Git identity** use git config to set the name and email of the user that will be used on the runner.
* **Maven prepare minor release** step executes the Maven release plugin to perform version updates and commits to repo. Only _prepare_ goal of the Maven release plugin is executed, since we don't want to package and send the artifact to some remote Maven repo.