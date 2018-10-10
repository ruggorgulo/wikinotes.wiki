# Table of Content
≡ [Linux](#linux)<br>
&nbsp; ⤷ [Eclipse](#eclipse)<br>
≡ [Windows](#linux)<br>
&nbsp;  ⤷ [Java](#java)<br>


# Linux
My specific situation:
* RHEL 6.9 without root access
* /home on NFS
* /local on local harddrive
* Java 1.8.0_151 installed by sysadmin
* http_proxy correctly set

## Eclipse
Download and install latest Eclipse (release 2018-09 in time of writing this). See script eclipse-linux-install.sh in this repo.


# Windows
My specific situation:
* Windows 7 Pro 64 bit without administrative righs
* Portable application can be executed

## Java

1. Download JDK portable installer from https://portableapps.com/apps/utilities/jdkportable64 This is an online installer (cca 1MB) that will download JDK during setup (cca 200MB download, cca 250MB installed).
2. Run the installer. My personal install location of choice is `C:\Programs\JDK8-Portable`
3. Open Control Panel
   1. Search for "env"
   2. Click "Edit environment variables for your account"
   3. Add new user variable:
      * Variable name: `JAVA_HOME`
      * Variable value: `C:\Programs\JDK8-Portable`
