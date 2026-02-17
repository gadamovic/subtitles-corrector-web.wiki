# Steps to release a new minor version of the app

1. ## Execute prepare minor release workflow
This workflow is executed manually and its purpose is to bump the Maven minor version by one, commit git tag with that version and prepare the project for the next development cycle. 
* Steps **Checkout repository** and **Set up JDK** checkout the code on the runner and prepare java environment
* **Configure Git identity** use git config to set the name and email of the user that will be used on the runner.
* **Maven prepare minor release** step executes the Maven release plugin to perform version updates and commits to repo. Only _prepare_ goal of the Maven release plugin is executed, since we don't want to package and send the artifact to some remote Maven repo. Maven release plugin is called with some JVM arguments: 
  1. -DprojectVersionPolicyId=SemVerMinorDevelopment tells the plugin to bump the minor version in the _semantic versioning_ formatted version.
  2. By specifying -DpreparationGoals=validate we skip the build that Maven would perform by default during release:prepare goal. So we shorten the duration of the workflow and assume that project will be in a deployable state when prepare minor version workflow is executed.
  3. We skip tests by specifying: -DskipTests
  4. -Dresume=false: maven release plugin is meant to be used by executing both prepare and perform goals and pushing artifact to a remote Maven repo. Also resume was designed to resume the failed release from some point. Since we always deploy from a clean runner, use prepare goal only and don't want additional files that release plugin is creating, we can set -DResume=false so we end up with a clean working directory after bumping a version. 
