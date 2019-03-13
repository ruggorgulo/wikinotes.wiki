# Server side: Ubuntu 18.04 
* add x2go ppa repository to /etc/apt/sources.list.d/x2go_ppa_repository.list
   ```
   deb http://ppa.launchpad.net/x2go/stable/ubuntu bionic main
   ```
* update apt packages
   ```
   apt-get update
   ```
* install x2go server
   ```
   apt-get install x2goserver x2goserver-xsession x2gomatebindings
   ```
* x2go service stop and manual start only
   ```
   systemctl stop x2goserver
   systemctl disable x2goserver
   ```


# Client side: Windows 10 without admin
* Download X2Go Client from https://wiki.x2go.org/ (version 4.1.2.0 in this moment)
* Open the .exe in 7-zip (see https://portableapps.com/apps/utilities/7-zip_portable )
* Extract the contents to `C:\Programs\X2GoClient`
* Delete subdir `$PLUGINSDIR\`
* In windows explorer right click on x2goclient.exe and select "Pin to Start"
* When executing, ignore windows defnder messages, it will work anyway. 