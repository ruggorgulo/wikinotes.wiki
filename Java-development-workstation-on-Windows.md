Table of content
* [Preparations](#preparations)
* [Portable apps](#portable-apps)
* [Git](#git-for-windows)
* [JDK 8](#jdk-8)
* [JDK 11](#jdk-11)
* [Eclipse](#Eclipse)
* :fire: [Java EoL note](#java-eol)

:warning: Eclipse 2018-09 is not fully functional when running on Java 11. It can however run on JRE 8 and use JDK 11 as compilation target.

:pencil: My specific situation:
* Windows 7 or 10 (64 bit) without administrator righs. 
* Windows 10 Developer mode (Settings → Update & Security → For Developers) is disabled and inaccessible
* Portable applications can be executed
* All programs are installed into subfolders under `C:\Programs`
* All work data subfolders are under C:\%USERNAME% or D:\%USERNAME% (or any other suitable _local_ drive)

### Links
* Git for Windows : https://git-scm.com/download/win
* Portable apps: https://portableapps.com/apps
* JDK 11 : https://jdk.java.net/11/
* Eclipse : http://www.eclipse.org/downloads/packages/

# Preparations

* Create directories
   - `C:\Programs\bin` - here will come various batch files
   - `C:\git` - top level dir for git repos
* Set user environment variables:
   1. Open Control Panel
   2. Search for "env"
   3. Click "Edit environment variables for your account"
   4. Edit user variable **Path**: add `C:\Programs\bin` to the front

# Portable apps

1. Go to https://portableapps.com/apps
1. Download apps and install them to subdirs of `C:\Programs`. Note: my experience with _PortableApps.com Platform_ is less than optimal - their control panel is too intrusive.
1. My Personal list of apps:
   * Development
      - Geany and Geany Plugins (Notepad++ is also considerable)
   * Internet
      - PuTTY Portable
      - WinSCP Portable
   * Utilities
      - 7-Zip Portable
      - BabelMap Portable
1. Additional usefull portable apps: Ifran View, Libre Office, Sumatra PDF or PDF-XChange Viewer or Foxit Reader, Firefox, VLC

Geany: my adjusted color scheme "ruggorgulo":
   - https://github.com/ruggorgulo/wikinotes/tree/master/geany
   - copy into `C:\Programs\GeanyPortable\App\Geany\data\colorschemes`

# Git for windows

1. download 64-bit Git for Windows Portable from
   https://git-scm.com/download/win
2. Run the exe and install into `C:\Programs\PortableGit`
3. Open _File Explorer_, navigate to C:\Programs\PortableGit and find _git-bash_
   * Windows 7 - drag it to _Start_ menu
   * Windows 10 - right click and choose _Pin to Start_

Now there are available lot of unix utilities, most notably
* git
* bash
* curl
* perl
* find, grep, sed, awk
* vi, nano

# JDK 8

## PortableApps way
1. Download jdkPortable 64 bit installer from https://portableapps.com/apps/utilities/jdkportable64
   - probably not the latest JDK available
2. Run the installer. It will download JDK during setup. My preferred target directory is `C:\JDK8-Portable`

## Direct way
1. Download latest JDK from https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
2. Do **not** run the installer, it requires admin rights.
3. Note: 
   * :+1: https://stackoverflow.com/questions/10891405/installing-jdk-without-administrator-privileges
   * https://stackoverflow.com/questions/930265/installing-java-manually-on-windows
   * https://www.whitebyte.info/programming/java/how-to-install-a-portable-jdk-in-windows-without-admin-rights 

# JDK 11

1. Download latest JDK 11 from https://jdk.java.net/11/
2. Unpack the zip file to dedicated directory (in my case to `C:\Programs\jdk-11`)

# Eclipse

1. Download Eclipse from https://www.eclipse.org/downloads/packages/ , particularly _Eclipse IDE for Java Developers Windows 64-bit_
1. Extract into C:\Programs\eclipse_<i>version</i>
1. Create directories
   * C:\data\eclipse-workspace
   * C:\data\maven-data
   * C:\data\gradle-data
   * C:\data\p2-data
1. Create file C:\data\maven-data\settings.xml as copy of settings.xml from here https://raw.githubusercontent.com/ruggorgulo/wikinotes/master/settings.xml
1. Edit C:\Programs\eclipse_<i>version</i>\eclipse.ini. Add just before -vmargs:
   ```
   -config
   C:/data/eclipse-workspace
   -data
   C:/data/eclipse-workspace
   -vm
   C:/Programs/JDK8-Portable/bin/javaw.exe
   ```
   modify existing value
   ```
   -Dosgi.instance.area.default=C:/eclipse-workspace
   ```
1. In _windows explorer_ right click on eclipse.exe and choose "Pin to start".
1. Run Eclipse and from menu choose Window → Preferences. Set:
   * Gradle
     - Gradle User Home: C:\data\gradle-data
   * Maven → User settings
     - User settings: `C:\data\maven-data\settings.xml`
   * Oomph  →  Bundle pools
     - delete preconfigured pool
     - create new pool: `C:\data\p2-data`
     - delete directory `C:\Users\<you>\.p2`
   * Team  → Git
     - Default repositoy folder: `N:\git`

See more [[Eclipse configuration|Eclipse configuration]].
# Java EoL

Once a Java SE version reaches “End of Public Updates”, any further updates will be available only to Customers and accessible through My Oracle Support and via corporate auto update where applicable.

After January 2019, businesses will need a commercial license to receive updates for Oracle Java SE products.
_Public updates for Java SE 8 released after January 2019 will not be available for business, commercial, or production use without a commercial license. However, public updates for Java SE 8 will be available for **individual, personal use** through at least the end of 2020._