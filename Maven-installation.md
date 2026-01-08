* [Download maven](https://maven.apache.org/download.cgi) using [`wget`](https://www.gnu.org/software/wget/manual/wget.html) => **Binary tar archive**
  - `wget <DOWNLOAD_URL_OF_MAVEN_ARCHIVE>`

* Unarchive it using [`tar`](https://www.commandlinux.com/man-page/man1/tar.1.html)
  - `tar xf <MAVEN_ARCHIVE>.tar`

* Move the unarchived directory into `/opt`
  - `mv <MAVEN_DIRECTORY_PATH> /opt`

* Add `MAVEN_HOME` to environment variables
  - `sudo nano /etc/environment`
  - `MAVEN_HOME="/opt/<MAVEN_DIRECTORY>"`
  - `source /etc/environment`

* Add its `bin` directory into the system-path **($PATH)**, so it can be invoked using the terminal.
  - `sudo nano /etc/profile`
  - `export PATH=$PATH:$MAVEN_HOME/bin`
  - `source /etc/profile`

***

![eiffel-tower-paris-france-EIFFEL0217-6ccc3553e98946f18c893018d5b42bde](https://github.com/user-attachments/assets/68229697-18d2-4004-91e9-538edf65cd30)

