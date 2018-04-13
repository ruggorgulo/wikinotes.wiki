Maven in 5 Minutes: https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html

# New project creation

See http://maven.apache.org/archetype/maven-archetype-plugin/usage.html<br/>
See http://maven.apache.org/archetype/maven-archetype-plugin/archetype-repository.html

As of Maven Archetype Plugin 3.0.0 the archetype resolution has changed. It is not possible anymore to specify the repository via the commandline, but instead the repositories as already specified for Maven are used. This means that also the mirrors and proxies are respected.

If you are behind http proxy, adjust maven configuration (linux: ${user.home}/.m2/settings.xml , windows: C:/Programs/apache-maven-3.5.3/conf/settings.xml):
```XML
<settings>
  ...
  <proxies>
   <proxy>
      <id>deutsche-boerse</id>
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

Run `mvn archetype:generate` and choose:
   1. _archetype_ either
      - j2ee-simple (A simple J2EE Java application)
      - quickstart
   2. _version_ the newest one is probably the best
   3. _groupId_ the java package "common path" part, e.g. com.company
   4. _artifactId_ the java package part just after the groupId, e.g. parser
   5. _version_ usually 1.0
   6. _package_ the groupId and artifact joined together, e.g. com.clearing.ccp.parser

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

# Linux

If you don't have 7z installed, the install it first:
`yum install p7zip p7zip-plugins`

See https://www.unixmen.com/install-apache-ant-maven-tomcat-centos-76-5/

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

# Windows

1. download latest maven ZIP file from http://www-eu.apache.org/dist/maven/maven-3/
1. Unpack it somewhere (e.g. to `C:/Programs/apache-maven-3.5.3`)
1. somewhere on the PATH (I use `C:/Programs/bin`) store two files (one is for "Commnad prompt" window, other one is for "Git Bash" window):

for "Commnad prompt" window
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
