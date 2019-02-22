Table of content
* [Preparations](#preparations)
* [Portable apps - optional but usefull](#portable-apps---optional-but-usefull)
* [Meld](#meld)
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

# Portable apps - optional but usefull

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
      - FreeCommander Portable
      - BabelMap 
1. Additional usefull portable apps: Irfan View, Libre Office, Sumatra PDF or PDF-XChange Viewer or Foxit Reader, Firefox, VLC

Geany: my adjusted color scheme [geany/ruggorgulo.conf](/ruggorgulo/wikinotes/tree/master/geany) and copy it into `C:\Programs\GeanyPortable\App\Geany\data\colorschemes`

# Meld

Meld is a visual diff and merge tool targeted at developers. Unfortunaltely the official verson from http://meldmerge.org/ is not portable and requires admin rights.
1. Download portable windows version
   * Check https://portableapps.com/apps whether Meld is available
   * or download from https://sourceforge.net/projects/mwayne/files/MeldPortable/
2. Run the installer. If windows defender complains, then click on "More info" and then click "Run anyway"
   * Select destination directory C:\Programs\MeldPortable
3. Add Meld to FreeCommander as compare program
   * Tools → Settings → Programs → Compare files
     * Filter: `☑ *.*`
     * Program: `C:\Programs\MeldPortable\App\Meld\Meld.exe`
     * Parameters: `%FileCompare1% %FileCompare2%`
4. Open _File Explorer_, navigate to `C:\Programs\PortableMeld\App\Meld` and find Meld
   * Windows 7 - drag it to _Start_ menu
   * Windows 10 - right click and choose _Pin to Start_

# Git for windows

1. download 64-bit Git for Windows Portable from
   https://git-scm.com/download/win
2. Run the exe and install into `C:\Programs\PortableGit`
3. Open _File Explorer_, navigate to C:\Programs\PortableGit and find _git-bash_
   * Windows 7 - drag it to _Start_ menu
   * Windows 10 - right click and choose _Pin to Start_
4. set Meld as git mergetool and git difftool 
   ```
   git config --global merge.tool meld
   git config --global mergetool.meld.path "C:/Programs/MeldPortable/App/Meld/Meld.exe"
   git config --global diff.tool meld
   git config --global difftool.meld.path "C:/Programs/MeldPortable/App/Meld/Meld.exe"
   ```
   and enjoy `git mergetool` and `git difftool` - they use the Meld now.
   See also
      * https://git-scm.com/docs/git-mergetool
      * https://git-scm.com/docs/git-difftool

With the Git also comes lot of unix utilities, most notably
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
1. Download latest **Server JDK** from Java download site http://www.oracle.com/technetwork/java/javase/downloads/index.html
   Although the download is called JRE, it contains a "normal" JDK (including the javac compiler etc.), there is just no browser integration.
2. extract the .tar.gz into `C:\Programs`. New subdir jdk1.8.0_<i>number</i> is created.


## Adjust user environment variables
   1. Open Control Panel
   2. Search for "env"
   3. Click "Edit environment variables for your account"
   4. Edit (or add) user variable **JAVA_HOME**: set to <tt>C:\Programs\jdk1.8.0_<i>number</i></tt>
   5. Edit user variable **Path**: add <tt>C:\Programs\jdk1.8.0_<i>number</i></tt> after the `C:\Programs\bin`

# JDK 11

1. Download latest JDK 11 from https://jdk.java.net/11/
2. Unpack the zip file to dedicated directory (in my case to `C:\Programs\jdk-11`)
3. Do **not** change JAVA_HOME nor Path environment variables

# Eclipse

1. Download Eclipse from https://www.eclipse.org/downloads/packages/ , particularly _Eclipse IDE for Java Developers Windows 64-bit_
1. Extract into C:\Programs\eclipse_<i>version</i>
1. Create directories
   * C:\data\eclipse-workspace
   * C:\data\maven-data
   * C:\data\gradle-data
   * C:\data\p2-data
1. Create file C:\data\maven-data\settings.xml
   * Get copy from [windows-workstation/maven/settings.xml](/ruggorgulo/wikinotes/tree/master/windows-workstation/maven)
   * Edit the local file and fill in correct proxy host
1. Edit C:\Programs\eclipse_<i>version</i>\eclipse.ini. Add just before -vmargs:
   <pre>
   -config
   C:/data/eclipse-workspace
   -data
   C:/data/eclipse-workspace
   -vm
   C:/Programs/<i><u>your-installed-sdk</u></i>/bin/javaw.exe
   </pre>
   modify existing value
   ```
   -Dosgi.instance.area.default=C:/data/eclipse-workspace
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
     - delete directory <tt>C:\Users\\<i>you</i>\\.p2</tt>
   * Team  → Git
     - Default repositoy folder: `N:\git`

See more [[Eclipse configuration|Eclipse configuration]].
# Java EoL

Once a Java SE version reaches “End of Public Updates”, any further updates will be available only to Customers and accessible through My Oracle Support and via corporate auto update where applicable.

After January 2019, businesses will need a commercial license to receive updates for Oracle Java SE products.
_Public updates for Java SE 8 released after January 2019 will not be available for business, commercial, or production use without a commercial license. However, public updates for Java SE 8 will be available for **individual, personal use** through at least the end of 2020._