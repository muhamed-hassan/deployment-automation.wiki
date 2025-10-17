# Build server:

![CI CD Pipeline in Testing Environment](https://github.com/muhamed-hassan/ci-cd-template/assets/17825804/43048bcf-0a1e-418e-a638-79c2aa99b204)

***

Periodical deployment is done manually via the [ci/cd](https://en.wikipedia.org/wiki/CI/CD) tool using a **one-shot-button** at the end of each sprint to save a ton of manual commands that should be executed during the development phase.

Install [`maven`](https://en.wikipedia.org/wiki/Apache_Maven) and [`nodejs`](https://en.wikipedia.org/wiki/Node.js) locally to get the most out from their **local-repository-storage** feature upon build because it acts as a cache that stores the downloaded dependencies (external libraries) on the first time on the disk, then it starts copying them from the disk directly instead of re-downloading them again on subsequent builds.

***

**Outcome of moving to [automated deployment](https://github.com/muhamed-hassan/safe_planet/wiki/Automated-Deployment):** [Code freeze](https://github.com/muhamed-hassan/safe_planet/wiki/Mandatory-Code-freeze-stage-upon-manual-deployment) period is decreased from `1 WEEK` to `1 DAY`.

**By design:** Works ONLY in testing-environment.

**Replication** `FROM` testing-environment `TO` production-environment occurs manually using the latest version of verified source code.

***

# Planned logic per git repository as [web | backend] component(s) AKA the steps that shall be translated into [`Jenkinsfile`](https://www.jenkins.io/doc/book/pipeline/jenkinsfile/):

1. **`Prepare:`** [Clone](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) the git repository of the component under deployment inside the `CI-CD_Machine`
2. **`Build:`** Build the source-code to generate a deployable package AKA the [binary executable code](https://en.wikipedia.org/wiki/Executable) inside the `CI-CD_Machine`
3. **`Cleanup:`** Kill the old version of the app in the `Target-Deployment-Machine`, then remove it from the disk
4. **`Prepare:`** Move the built deployable package to the `Target-Deployment-Machine`
5. **`Execute:`** Run/Execute the deployment package 📦 in the `Target-Deployment-Machine`
6. **`Cleanup:`** Remove the cloned git repository from the `CI-CD_Machine`

Those steps shall be written according to the use case under hand inside `Jenkinsfile` properly.

[Instructions of working with [web | backend] component(s)](https://github.com/muhamed-hassan/ci-cd-template/wiki/Instructions-according-to-the-component-type)

# [Instructions to automate android apks deployment](https://github.com/muhamed-hassan/ci-cd-template/wiki/Instructions-to-automate-android-apks-deployment)

***
***

# Preparing the `CI/CD Server` of `testing-env`:

* Install [Jenkins tool](https://www.jenkins.io/doc/book/installing/linux/) as a **Senior System Admin [Linux Based]**.

* Share the [DNS](https://en.wikipedia.org/wiki/Domain_Name_System) of the `CI/CD Server` with **(Junior | Senior) DevOps Engineers** to start their job properly later. 
  - Example: `ci-cd.testing-environment.org`

* [Install maven](https://github.com/muhamed-hassan/ci-cd-template/wiki/Maven-installation).

* Install nodejs.

***
***

# Nice to have a look at [`official documentation`](https://www.jenkins.io/doc/) upon need.

***

# References:

* [System Administration](https://github.com/muhamed-hassan/safe_planet/wiki/System-Administration)

* [Software Deployment](https://github.com/muhamed-hassan/safe_planet/wiki/Software-Deployment)

* [Useful cheat sheet](https://github.com/muhamed-hassan/ci-cd-template/wiki/Useful-cheat-sheet)

***

![54a6c121fb8f69789c4a01d6e39e4fa8](https://github.com/user-attachments/assets/b09ba146-4cf4-4018-8432-29a9dec3956f)
