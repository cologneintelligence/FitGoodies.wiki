# For FitGoodies Developers
## Releasing a new Maven Version

The basic steps are all documented here: https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide

To do a FitGoodies release, follow these steps:

* Make a clean checkout of the master
* Update the archetype template-pom to the new FitGoodies version, do a checkin
* Just to be sure, run mvn release:clean
* Run mvn release:prepare, provide the new version number(s). Note: On tests, this did not work with cygwin, use either linux or cmd.exe in Windows. You also need your gnupg-Key here!
* Run mvn release:perform
* Follow [Step 8 of the above user guide](https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide#SonatypeOSSMavenRepositoryUsageGuide-8.ReleaseIt)
* Update the [[FirstSteps]] page 

## Release a new jar version (sourceforge)

TODO: update this part for github

* Check out the clean and tagged release
* Make sure you have ant and maven-ant-tasks installed
* Change to the fitgoodies subdirectory
* Run mvn package-all -Dversion=x.y.z -Dmaven=/path/to/maven/home
* Upload the three artifacts to sourceforge 