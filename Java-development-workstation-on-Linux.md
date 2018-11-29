# Table of Content
* [JDK 8](#jdk-8)<br>
* [JDK 11](#jdk-11)<br>
* [Eclipse](#eclipse)<br>
* [Java EoL note](#java-eol)

:warning: Eclipse 2018-09 is not fully functional when running on Java 11. It can however run on JRE 8 and use JDK 11 as compilation target.

:pencil: My specific situation:
* RHEL 6.9 without root access
* /home on NFS
* /local on local harddrive
* JDK 1.8.0_151 installed by sysadmin
* http_proxy correctly set

### Links
* JDK 11 : https://jdk.java.net/11/
* Eclipse : http://www.eclipse.org/downloads/packages/

# JDK 8

already installed JDK 1.8.0_151. This is "good enough".

# JDK 11
* Download latest JDK 11 from https://jdk.java.net/11/
* Unpack the tarball to dedicated directory (in my case to /local/jdk11)
* Do **not** change environment variable JAVA_HOME

# Eclipse

Download and install latest Eclipse (release 2018-09 in time of writing this). See script [eclipse-linux-install.sh](/ruggorgulo/wikinotes/blob/master/eclipse-linux-install.sh) in this repo.


See more [[Eclipse configuration|Eclipse configuration]].

# Java EOL

After January 2019, businesses will need a commercial license to receive updates for Oracle Java SE products.
_Public updates for Java SE 8 released after January 2019 will not be available for business, commercial, or production use without a commercial license. However, public updates for Java SE 8 will be available for **individual, personal use** through at least the end of 2020._

