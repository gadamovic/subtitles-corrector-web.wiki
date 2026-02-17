# Steps to release a new minor version of the app

1. ## Prepare minor release workflow
This workflow is executed manually and its purpose is to bump the Maven minor version by one, commit git tag with that version and prepare the project for the next development cycle. 
* Steps **Checkout repository** and **Set up JDK** checkout the code on the runner and prepare java environment
* **Configure Git identity** use git config to set the name and email of the user that will be used on the runner.
* **Maven prepare minor release** step executes the Maven release plugin to perform version updates and commits to repo. Only _prepare_ goal of the Maven release plugin is executed, since we don't want to package and send the artifact to some remote Maven repo. Maven release plugin is called with some JVM arguments: 
  1. **-DprojectVersionPolicyId=SemVerMinorDevelopment** tells the plugin to bump the minor version in the _semantic versioning_ formatted version.
  2. **-DpreparationGoals=validate** skips build process that Maven would perform by default during release:prepare goal. So we shorten the duration of the workflow and assume that project will be in a deployable state when prepare minor version workflow is executed.
  3. **-DskipTests:** skip tests
  4. **-Dresume=false:** maven release plugin is meant to be used by executing both prepare and perform goals and pushing artifact to a remote Maven repo. Also resume was designed to resume the failed release from some point. Since we always deploy from a clean runner, use prepare goal only and don't want additional files that release plugin is creating, we can set -DResume=false so we end up with a clean working directory after bumping a version. 

2. ## Release deploy workflow
This workflow is executed manually and it takes the tag version (pushed to git by maven release plugin) as a parameter to perform the release from.

* **Checkout repository** step checkouts the repo at the provided tag
* **Extract version** step defines the _id=version_, so it could be referenced by other steps when written to $GITHUB_OUTPUT
* **Set up JDK** sets the JDK of the runner
* **Setup SSH key** sets the ssh key to be used with Ansible to perform automations on hosts. Private key is kept as a github secret and is written to the ~/.ssh/id_rsa.pem file to be used by the ssh clients.
* **Add EC2 host key** adds the host ip address as a known host for the ssh client to connect to
* **Setup Ansible Vault** creates a file and stores Ansible Vault password to it, so Ansible could read some encrypted variables
* **Install Compatible Ansible** installs Ansible and Python versions that are compatible with the host machine
* **Configure AWS credentials** is specifying role to assume so the runner could push built Docker images to Amazon ECR. Role is created on AWS and policy with needed permissions attached to it.
* **Login to ECR** logs in to ECR
* **Build Docker image** builds docker image of the subtitles-corrector application and names it with the version extracted in "Extract version" step. This step uses multi-stage Dockerfile that builds the application using Maven in the first stage, and copies the built artifact (jar file) to the image and starts the java process in the second stage. The first stage could be also implemented separately (outside of Dockerfile) and then Dockerfile would only copy the artifact from the runner into the image.
* **Tag image** tags a docker image so docker would know where to push the image. If registry is specified in the tag - docker will use that registry, if not Docker Hub is default.
* **Push image** pushes image to the ECR.
* **Deployment** executes Ansible playbook that executes commands on the host machines, and everything up to this point was executed on the runner.

3. ## Ansible deployment
This part of the deployment is initiated from the Release deploy workflow after docker image is built and pushed to ECR. This stage is responsible for setting up the host machine to support running an application and pulling image from ECR and starting it on the host machine(s).