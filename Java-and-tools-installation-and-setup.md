# Table of Content
≡ [Linux](#linux)<br>
&nbsp; ⤷ [Java](#java)<br>
&nbsp; ⤷ [Eclipse](#eclipse)<br>
≡ [Windows](#linux)<br>
&nbsp; ⤷ [Java](#java)<br>
&nbsp; ⤷ [Eclipse](#eclipse-1)<br>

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
* Windows 7 Pro 64 bit without administrative righs
* Portable application can be executed
* Drive D: used for local data to limit (roaming) profile size

## Java

1. Download JDK portable installer from https://portableapps.com/apps/utilities/jdkportable64 This is an online installer (cca 1MB) that will download JDK during setup (cca 200MB download, cca 250MB installed).
2. Run the installer. My personal install location of choice is `C:\Programs\JDK8-Portable`
3. Open Control Panel
   1. Search for "env"
   2. Click "Edit environment variables for your account"
   3. Add new user variable:
      * Variable name: `JAVA_HOME`
      * Variable value: `C:\Programs\JDK8-Portable`

## Eclipse

1. Download Eclipse from https://www.eclipse.org/downloads/packages/ , particularly _Eclipse IDE for Java Developers Windows 64-bit_
1. Extract into C:\Programs\eclipse_<i>version</i>
1. Create directories
   * D:\eclipse-config
   * D:\eclipse-workspace
1. Edit C:\Programs\eclipse_<i>version</i>\eclipse.ini. Add just before -vmargs:
   ```
   -config
   d:/eclipse-config
   -data
   d:/eclipse-config
   -vm
   c:/Programs/JDK8-Portable/jre/bin/javaw.exe
   ```
   modify existing value
   ```
   -Dosgi.instance.area.default=D:/eclipse-workspace
   ```
1. Drag eclipse.exe to start menu to create an item for it.
1. Run Eclipse and from menu choose Window → Preferences. Set:
   * Code Recommenders → Completions
     - [X] Subtypes - Completion Processor
   * Gradle
     - Gradle User Home: D:\gradle-data
   * Java → Code Coverage
     - [X] Remove coverage sessions for removed launches
   * Java → Code style → Code templates → Configure generated ...  →  Code  → Catch block body
     ```
     throw new RuntimeException(${exception_var}.getMessage());
     ```
   * Java → Editor
     - [X] Light bulb for quick assists
   * Java → Editor → Content Assist
     - [ ] Insert single proposals automatically
     - Auto activation triggers for Java: `.abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ`
   * Java → Editor → Templates
     - edit **try_catch**:
       ```
       try {
	   ${line_selection}${cursor}
       } catch (${Exception} ${exception_variable_name}) {
           throw new RuntimeException(${exception_var}.getMessage());
       }
       ```
     - new **sopl**:
       ```
       System.out.println(${word_selection}${});${cursor}
       ```
   * Maven → User settings
     - User settings: `D:\maven-data\settings.xml`
   * Oomph  →  Bundle pools
     - delete preconfigured pool
     - create new pool: `D:\p2-data`
     - delete directory `C:\Users\<you>\.p2`
   * Team  → Git
     - Default repositoy folder: `N:\git`
