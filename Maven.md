### Contents
* [Tips and tricks](#tips-and-tricks)
* [Proxy settings](#proxy-settings)
* Installation
   * [Installation on Linux](#installation-on-linux)
   * [Installation on Windows](#installation-on-windows)
* [New project creation](#new-project-creation)
 
### Links
* Maven in 5 Minutes: https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html
* Settings Reference: https://maven.apache.org/settings.html

#### Plugins
* Apache Maven Assembly Plugin: http://maven.apache.org/plugins/maven-assembly-plugin/index.html
* Application Assembler Maven Plugin: http://www.mojohaus.org/appassembler/appassembler-maven-plugin/index.html


# Tips and tricks

##### Dependency tree

```
mvn dependency:tree
```
* As of Maven 3.5.0 and maven-dependency-plugin 2.8, `-DoutputFile=/path/to/file.txt` works with no warning.
* mvn dependency:tree does not print transitive dependencies through the parent pom, making this unappropriate for debugging purposes

Adding the
```xml
<plugin>
    <groupId>org.apache.servicemix.tooling</groupId>
    <artifactId>depends-maven-plugin</artifactId>
</plugin>
```
plugin produces a classes/META-INF/maven/dependencies.properties file with the project dependencies easily parseable.

# Proxy settings

If you are behind http proxy, adjust maven configuration (
linux: `${user.home}/.m2/settings.xml` ,
windows: `C:/Programs/apache-maven-3.5.3/conf/settings.xml`
):
```XML
<settings>
  ...
  <proxies>
   <proxy>
      <id>my-proxy</id>
      <active>true</active>
      <protocol>http</protocol>
      <username></username>
      <password></password>
      <host>webproxy.mycompany.com</host>
      <port>8080</port>
      <nonProxyHosts>*.mycompany.com|*.myothercompany.com</nonProxyHosts>
    </proxy>
  </proxies>
  ...
</settings>
```
# Installation

## Installation on Linux

Use `unzip` or `7z` to extract the archive. If I don't have 7z installed, then install it first:
`yum install p7zip p7zip-plugins` (Debian/Ubuntu: `apt-get install p7zip-full`)

See also https://www.unixmen.com/install-apache-ant-maven-tomcat-centos-76-5/

1. Download and unpack into /opt
   ```Shell
   MVN_VER='3.5.3'
   cd /tmp
   wget -c http://www-eu.apache.org/dist/maven/maven-3/${MVN_VER}/binaries/apache-maven-${MVN_VER}-bin.zip
   cd /opt
   7z x /tmp apache-maven-${MVN_VER}-bin.zip
   ```

2. create file /etc/profile.d/maven.sh
   ```Shell
   MAVEN_HOME=/opt/maven
   PATH=$MAVEN_HOME/bin:$PATH
   export PATH MAVEN_HOME
   ``` 

## Installation on Windows

1. download latest maven ZIP file from http://www-eu.apache.org/dist/maven/maven-3/
1. Unpack it somewhere (e.g. to `C:/Programs/apache-maven-3.5.3`)
1. somewhere on the PATH (I use `C:/Programs/bin`) store two files (one is for "Command prompt" window, other one is for "Git Bash" window):

for "Command prompt" window
```Batchfile
@REM Apache Maven Startup  for my very custom directories
@REM   JAVA_HOME          Must point at your Java Development Kit installation.
set JAVA_HOME=C:\Programs\JDK8-Portable
@REM   PATH               Include JDK binaries
set PATH=C:\Programs\JDK8-Portable\bin;%PATH%
@REM   MAVEN_HOME
set MAVEN_HOME=C:\Programs\apache-maven-3.5.3
call %MAVEN_HOME%\bin\mvn.cmd %*
```

for "Git Bash" window
```Shell
#!/bin/sh
# -----------------------------------------------------------------------------
# Apache Maven Startup for my very custom directories
#
#   JAVA_HOME       Must point at your Java Development Kit installation.
export JAVA_HOME='/c/Programs/JDK8-Portable'
export PATH="$JAVA_HOME/bin:$PATH"
MAVEN_HOME='/c/Programs/apache-maven-3.5.3'
exec "$MAVEN_HOME/bin/mvn" "$@"
```

# New project creation

See http://maven.apache.org/archetype/maven-archetype-plugin/usage.html<br/>
See http://maven.apache.org/archetype/maven-archetype-plugin/archetype-repository.html


Run `mvn archetype:generate` and choose:
   1. _archetype_ either
      - j2ee-simple (A simple J2EE Java application)
      - quickstart
   2. _version_ the newest one is probably the best
   3. _groupId_ the java package "common path" part, e.g. `com.company`
   4. _artifactId_ the java package part just after the groupId, e.g. `project`
   5. _version_ usually `1.0`
   6. _package_ the groupId and artifact joined together, e.g. `com.company.project`

It results in in following directory structure on disk
```
project
|-- pom.xml
`-- src
    |-- main
    |   `-- java
    |       `-- com
    |           `-- company
    |               `-- project
    |                   `-- App.java
    `-- test
        `-- java
            `-- com
                `-- company
                    `-- project
                        `-- AppTest.java

11 directories, 3 files
```

