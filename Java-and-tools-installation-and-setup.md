# Table of Content
* [Linux](#linux)<br>
   * [Java](#java)<br>
   * [Eclipse](#eclipse)<br>
* [Windows](#linux)<br>
   * [Java](#java)<br>
   * [Eclipse](#eclipse-1)<br>

# Java EOL

After January 2019, businesses will need a commercial license to receive updates for Oracle Java SE products.
_Public updates for Java SE 8 released after January 2019 will not be available for business, commercial, or production use without a commercial license. However, public updates for Java SE 8 will be available for **individual, personal use** through at least the end of 2020._

# Linux
My specific situation:
* RHEL 6.9 without root access
* /home on NFS
* /local on local harddrive
* Java 1.8.0_151 installed by sysadmin
* http_proxy correctly set

## Java
* Download latest JDK 11 from https://jdk.java.net/11/
* Unpack the tarball to dedicated directory (in my case to /local/jdk11)
* Adjust environment variable JAVA_HOME

## Eclipse
Download and install latest Eclipse (release 2018-09 in time of writing this). See script [eclipse-linux-install.sh](/ruggorgulo/wikinotes/blob/master/eclipse-linux-install.sh) in this repo.


# Windows

My specific situation:
* Windows 10 (64 bit) without administrative righs
* Portable application can be executed

## Java
Once a Java SE version reaches “End of Public Updates”, any further updates will be available only to Customers and accessible through My Oracle Support and via corporate auto update where applicable

1. Download latest JDK 11 from https://jdk.java.net/11/
2. Unpack the tarball to dedicated directory (in my case to C:\Programs\jdk-11)
3. Open Control Panel
   1. Search for "env"
   2. Click "Edit environment variables for your account"
   3. Add new user variable:
      * Variable name: `JAVA_HOME`
      * Variable value: `C:\Programs\jdk-11`

## Eclipse

1. Download Eclipse from https://www.eclipse.org/downloads/packages/ , particularly _Eclipse IDE for Java Developers Windows 64-bit_
1. Extract into C:\Programs\eclipse_<i>version</i>
1. Create directories
   * C:\eclipse-workspace
1. Edit C:\Programs\eclipse_<i>version</i>\eclipse.ini. Add just before -vmargs:
   ```
   -config
   C:/eclipse-workspace
   -data
   C:/eclipse-workspace
   -vm
   C:/Programs/jdk-11/bin/javaw.exe
   ```
   modify existing value
   ```
   -Dosgi.instance.area.default=C:/eclipse-workspace
   ```
1. In _windows explorer_ right click on eclipse.exe and choose "Pin to start".
1. Run Eclipse and from menu choose Window → Preferences. Set:
   * Gradle
     - Gradle User Home: D:\gradle-data
   * Maven → User settings
     - User settings: `C:\maven-data\settings.xml`
   * Oomph  →  Bundle pools
     - delete preconfigured pool
     - create new pool: `C:\p2-data`
     - delete directory `C:\Users\<you>\.p2`
   * Team  → Git
     - Default repositoy folder: `N:\git`

See more [[Eclipse configuration|Eclipse configuration]].