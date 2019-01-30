This page describes how we use branches and tags with every new release.

## Background
1. Releases are always made from the `master` branch
1. Releases are tagged by GitHub for the release version
1. IntelliJ is used to build the artifacts for the release
1. For simplicity both `schemas` and `generator` projects will be 'build' for every release - even if only one has changed.
1. The artifacts are uploaded to the release page in GitHub
1. The release page will detail the changes since the previous release

Setting up IntelliJ to produce the artifacts:
This presumes there are no artifacts setup already,

## Creating a release
1. Click `File` | `Project Structure...`
1. Click `Artifacts`
1. Click `+`, choose `JAR` then `From module with dependencies...`
1. Select the `generator` project in the `Module` dropdown
1. Select the `App` class as the `Main Class`
1. Change the Directory for META-INF... to _&lt;repo path&gt;_\generator\src\main\java to _&lt;repo path&gt;_\generator\src\main\resources
1. Click `OK`
1. Click `+`, choose `JAR` then `From module with dependencies...`
1. Select the `schemas` project in the `Module` dropdown
1. Click `OK`
1. Click `OK` to close the `Project Structure` window

IntelliJ is now configured, to build the artifacts:
1. Click `Build` | `Build Artifacts...`
1. Click `All Artifacts` | `Build`
1. You'll find the files here: _&lt;repository-root&gt;_\classes\artifacts\schemas and _&lt;repository-root&gt;_\classes\artifacts\generator

Once the artifacts have been generated, we will configure InjelliJ to build the executable jar file:
1. click `Run` | `Edit Configurations...`
1. Click `+`, choose `Maven`
1. Select `<repository-root>\generator` for the working directory
1. Enter `assembly:single` into the command line
1. Click `OK`
1. From the Run menu, select `Run` | `generator [assembly:single]`.
1. The jar file will be generated in `<repository-root>\generator\target\generator.jar`


----

Building via Maven

### Installing Maven on Windows (without the Unix subsystem)
1. Download maven from [Maven downloads page](https://maven.apache.org/download.cgi)
1. Extract downloaded ZIP to a directory
1. Updated `PATH` environment variable to include `<extracted-path>\bin` (e.g. C:\Program Files\apache-maven-3.6.0\bin)
1. Ensure `JAVA_HOME` environment variable is set
1. Close and reopen command prompt (or restart Windows)
1. run `mvn --version` to prove maven is configured properly

### Installing Maven on a debian linux (including Windows Subsystem for Linux)
1. run the command `sudo apt install maven`

### Building package with Maven
1. CD to `<repository-root>`
1. `mvn install` (will build and test both schemas and generator projects)
1. `mvn assembly:single -pl :generator` (adapts generator package into executable package with all required dependencies)
1. Generator release package can be found in `<repository-root>\generator\target\generator.jar`
1. Schemas package can be found in `<repository-root>\schemas\target\schemas-1.0-SNAPSHOT.jar`
1. Rename schemas JAR file to `schemas.jar`
1. Draft a new release in GitHub (see instructions at top of this page)
