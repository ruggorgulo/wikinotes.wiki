# Git

### Http Proxy
Don't worry about https. As long as the specified proxy server supports http, and https, then one entry in the config file will suffice.

Global:
```
git config --global http.proxy http://myusername:mypassword@myproxyserver:8080
```

Single repository:
```
cd /my/git/repository
git config http.proxy http://myusername:mypassword@myproxyserver:8080
```
