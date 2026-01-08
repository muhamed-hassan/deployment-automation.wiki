![dhzlf0l-b4017fc6-ee2c-4da3-827f-be16006895bd](https://github.com/user-attachments/assets/380e1bd6-2947-43c3-a4ab-d89cf78d0bf8)

***

- Preparing the deployable package inside `DEPLOYMENT-AUTOMATION_Machine`: 
  - Run this command `mvn clean package` from the root directory of the project to **build** the deployable package, 
  - Then **move** `target/app.jar` via [ssh](https://en.wikipedia.org/wiki/Secure_Shell) to the target machine where `app` represents the `appName` not a constant name inside `pom.xml file`

- Bootup the app inside `Target-Deployment-Machine`: 
  - Go to the directory that contains `<appName>.jar`
  - Run `java -jar <appName>.jar -Dspring.profiles.active=testing`