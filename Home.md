![CI CD Pipeline in Testing Environment](https://github.com/muhamed-hassan/ci-cd-template/assets/17825804/43048bcf-0a1e-418e-a638-79c2aa99b204)

***

Periodical deployment is done manually via the [ci/cd](https://en.wikipedia.org/wiki/CI/CD) tool using a one-shot-button at the end of each sprint to save a ton of commands that should be executed during the development phase.

***

**Outcome of moving to [automated deployment](https://github.com/muhamed-hassan/safe_planet/wiki/Automated-Deployment):** [Code freeze](https://github.com/muhamed-hassan/safe_planet/wiki/Mandatory-Code-freeze-stage-upon-manual-deployment) period is decreased from `1 WEEK` to `1 DAY`.

**By design:** Works ONLY in testing-environment.

**Replication** `FROM` testing-environment `TO` production-environment occurs manually using the latest version of verified source code.

***

### Planned logic per git repository as [web | backend] component(s) AKA the steps that shall be translated into `Jenkinsfile`:

1. **`Prepare:`** [Clone](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) the git repository of the component under deployment inside the `CI-CD_Machine`
2. **`Build:`** Build the source-code to generate a deployable package AKA the [binary executable code](https://en.wikipedia.org/wiki/Executable) inside the `CI-CD_Machine`
3. **`Cleanup:`** Kill the old version of the app in the `Target-Deployment-Machine`, then remove it from the disk
4. **`Prepare:`** Move the built deployable package to the `Target-Deployment-Machine`
5. **`Execute:`** Run/Execute the deployment package 📦 in the `Target-Deployment-Machine`
6. **`Cleanup:`** Remove the cloned git repository from the `CI-CD_Machine`

Those steps shall be written according to the use case under hand inside `Jenkinsfile` properly.

***

Entry [URL](https://en.wikipedia.org/wiki/URL) of Jenkins which is installed inside the `CI/CD Server` shall be shared later with **Senior DevOps Engineers** to start their job properly AKA the [URL](https://en.wikipedia.org/wiki/URL) of the `CI-CD_Machine` which get Jenkins installed to such kind of work.