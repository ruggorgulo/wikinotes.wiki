# Docs
* [Gradle User Manual](https://docs.gradle.org/current/userguide/userguide.html)
* [Building Java projects](https://docs.gradle.org/current/userguide/building_java_projects.html)
* [Dependency Management for Java Projects](https://docs.gradle.org/current/userguide/dependency_management_for_java_projects.html)

# Tricks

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
