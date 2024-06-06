# In the future check the below well:

[Manual deployment process](https://github.com/muhamed-hassan/safe_planet/wiki/Manual-Deployment#custom-case-regarding-mobile-app-deployment) which will be automated.

Before deploying during the testing-phase, you have to **`STOP`** the testing process and let them connect their physical mobile devices as cell phones and tables to a **main-usb-controller** which is connected to the laptop of the **DevOps guy**.

### Testing environment:

**DevOps guy** will trigger the automated-deployment via the **`CI-CD_Machine`** that shall automate those instructions:
* **`Prepare:`** [Clone](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) the git repository of the mobile-frontend component inside the `CI-CD_Machine`
* **`BUILD:`** Build the source-code to generate a deployable package AKA the [binary executable code](https://en.wikipedia.org/wiki/Executable) inside the `CI-CD_Machine` which is called **apk** in this case
* **`INSTALL:`** Install this **apk** over those N connected physical mobile devices
* **`CLEANUP:`** Remove the cloned git repository from the `CI-CD_Machine`

![1_3gYyhbX-1AI8krb3HmnhGA](https://github.com/muhamed-hassan/ci-cd-template/assets/17825804/d78a1e3e-5d59-4528-ae7f-692d35800592)
