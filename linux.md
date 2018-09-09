![](img/aspera.png)
### Install and run it on you own Server

AsperaBrowser can run on the same system as the Aspera Highspeed Transfer Server or on a separate system with https access to the NodeAPI of the Transfer Server.
The easiest way to install AsperaBrowser is to use the npm module.

### Install on CentOS
(all steps need to run root)
#### :wrench: Beta version: docu and setup currently under work!

Install Node.js 
- https://nodejs.org/en/download
- https://nodejs.org/en/download/package-manager/

```
curl --silent --location https://rpm.nodesource.com/setup_8.x | sudo bash -
yum -y install nodejs
```

Install asperabrowser (global)
```
npm i -g asperabrowser
```

config systemd to run asperabrowser as service and start the service
```
asperabrowser --config
```

check status
```
asperabrowser -s
```

(optional) copy config files for customization 
```
asperabrowser --defaults
```
