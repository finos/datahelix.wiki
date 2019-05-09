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

Building via Gradle

### Installing Gradle on Windows
Download and install Gradle, following the [Gradle install instructions](https://gradle.org/install/)

### Migrating from Maven to Gradle
1. After pulling, verify that `build.gradle` is present, and `pom.xml` is missing
1. Delete `.idea/compilers.xml` file
1. `File -> Invalidate caches and restart`
1. Import Gradle Project, accepting the local wrapper
1. If any issues occur it may be worth restarting again. Cloning the repo again is a safe fallback option.

### Building package with Gradle
1. CD to `<repository-root>`
1. `gradle :generator:build :schema:build` (will build and test both schemas and generator projects)
1. Generator release package can be found in `<repository-root>\generator\build\libs\`
1. Schemas package can be found in `<repository-root>\schemas\build\libs\`
1. Draft a new release in GitHub (see instructions at top of this page)

Building via Maven (Legacy)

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
1. Schemas package can be found in `<repository-root>\schemas\target\schemas.jar`
1. Draft a new release in GitHub (see instructions at top of this page)

### Testing the release
Run the following tests over the produced .jar file once it has been built. These tests should be run before the .jar file is uploaded.

1. `java -jar generator.jar generate --replace -t interesting -n 1000 profile.json output/interesting-1000.csv`
1. `java -jar generator.jar generate --replace -t random -n 1000 profile.json output/random-1000.csv`
1. `java -jar generator.jar generate --replace -t random --violate -n 100 profile.json output/`
1. `java -jar generator.jar generate --replace -t random -o json -n 100 profile.json output/random-100.json`

All of the above should succeed given the following profile:
```json
{
  "description": "graduates",
  "schemaVersion": "0.1",
  "fields": [
    { "name": "first-name" },
	{ "name": "age" },
	{ "name": "date_of_graduation" },
	{ "name": "gender" }
  ],
  "rules": [
	{ 
		"rule": "data types",
		"constraints": [
			{
			  "field": "first-name",
			  "is": "ofType",
			  "value": "string"
			},
			{
			  "field": "age",
			  "is": "ofType",
			  "value": "integer"
			},
			{
			  "field": "date_of_graduation",
			  "is": "ofType",
			  "value": "datetime"
			},
			{
			  "field": "gender",
			  "is": "ofType",
			  "value": "string"
			},
			{
				"not": { "field": "first-name", "is": "null" }
			},
			{
				"not": { "field": "age", "is": "null" }
			}		
		]  
	},
	{
		"rule": "content",
		"constraints": [
			{
			  "field": "first-name",
			  "is": "matchingRegex",
			  "value": "[A-Z]{1}[a-z]{0,9}"
			},
			{
			  "field": "age",
			  "is": "greaterThanOrEqualTo",
			  "value": 18
			},
			{
			  "field": "age",
			  "is": "lessThan",
			  "value": 99
			},
			{
			  "field": "date_of_graduation",
			  "is": "afterOrAt",
			  "value": { "date": "2001-01-01T00:00:00.000" }
			},
			{
			  "field": "date_of_graduation",
			  "is": "before",
			  "value": { "date": "2019-01-01T00:00:00.000" }
			},
			{
			  "field": "gender",
			  "is": "inSet",
			  "values": [ "M", "F" ]
			}
		]
	}
  ]
}
```