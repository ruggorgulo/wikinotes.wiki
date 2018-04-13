# Git

### Http Proxy

##### Global:
```
git config --global http.proxy http://myusername:mypassword@myproxyserver:8080
```

##### Single repository:

1. create local directory:
   ```
   mkdir wikinotes-ruggorgulo
   cd wikinotes-ruggorgulo
   ```
1. create local repository:
   ```
   git init
   ```
1. add remote:
   ```
   git remote add origin https://github.com/ruggorgulo/wikinotes.git
   ```
1. set proxy just for this repo:
   ```
   git config http.proxy http://myusername:mypassword@myproxyserver:8080
   ```
   Don't worry about https. As long as the specified proxy server supports http, and https, then one entry in the config file will suffice.
1. pull for the first time:
   ```
   git pull origin master
   ```
1. set tracking information:
   ```
   git branch --set-upstream-to=origin/master master
   ```

Now it is possible to do just `git pull` or `git push` without any extra parameters.