Contents
* [Docs](#docs)
* Tricks
   * [Externalize versions to variables](#externalize-versions-to-variables)
   * [update Gradle](#update-gradle)

# Docs
* [Gradle User Manual](https://docs.gradle.org/current/userguide/userguide.html)
* [Building Java projects](https://docs.gradle.org/current/userguide/building_java_projects.html)
* [Dependency Management for Java Projects](https://docs.gradle.org/current/userguide/dependency_management_for_java_projects.html)

# Tricks

### update Gradle
1. find current Gradle version : `./gradlew --version`
1. find latest release: https://gradle.org/releases
1. stop gradle daemon `./gradlew --stop`
1. update Gradle version: `./gradlew --no-daemon wrapper --gradle-version <gradle-version>`
1. delete remnants of old gradle version `rm -rf .gradle`
1. check and commit new gradle version to repository

### Externalize versions to variables
<pre>
ext.versions = [
	sfl4j: '1.7.25'
]
	
dependencies {
	implementation group: 'org.slf4j', name: 'slf4j-api', version: <b>"${versions.sfl4j}"</b>
	implementation group: 'org.slf4j', name: 'slf4j-simple', version: <b>"${versions.sfl4j}"</b>
}
</pre>
