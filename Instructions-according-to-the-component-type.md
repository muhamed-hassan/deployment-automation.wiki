### Java components:

- Preparing the deployable package inside `CI-CD_Machine`: 
  - Run this command `./mvnw clean package` from the root directory of the project to **build** the deployable package, 
  - Then **move** `target/app.jar` via [ssh](https://en.wikipedia.org/wiki/Secure_Shell) to the target machine where `app` represents the `appName` not a constant name inside `pom.xml file`

- Bootup the app inside `Target-Deployment-Machine`: 
  - Go to the directory that contains `<appName>.jar`
  - Run `java -jar <appName>.jar -Dspring.profiles.active=testing`

***

### JavaScript component:

- `TODO` as a homework => do some research about packaging the `react-app` and profiling with support of `Senior JavaScript developers`

- `Hint:` use profiling for smooth control