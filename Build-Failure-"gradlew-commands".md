# Application Build Failure Remedy

Sometimes the ` build gradle ` cache needs to be cleared before the application can be succesfully built.

Below are a few commands that may help resole build failure issues using ` gradlew ` commands



## Helpful Web Resources

https://docs.gradle.org/current/userguide/command_line_interface.html

## Helpful Terminal Commands

### Change to the directory where the ` gradlew ` commands can be issued 

` cd android `

### Clean build of the gradle

` ./gradlew clean ` or ` gradlew clean `

### Create a ` shadowJar ` file

` ./gradlew shadowJar ` or ` gradlew shadowJar `

### Updating dependencies

` compileJava `


