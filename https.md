## configure for Htts 
#### :wrench: Beta version: docu and setup currently under work!

todo: create docu


# linux
``` shell
yum install -y epel-release
yum install -y certbot
pip install --upgrade --force-reinstall 'requests==2.6.0' urllib3
certbot certonly --standalone -d mhoff.asperademo.com
cp /etc/letsencrypt/live/mhoff.asperademo.com/fullchain.pem ssl.cert
cp /etc/letsencrypt/live/mhoff.asperademo.com/privkey.pem ssl.key
```

# renew (stop asperabrowser or other http/s)
```shell
systemctl stop asperabrowser
certbot renew
cp /etc/letsencrypt/live/mhoff.asperademo.com/fullchain.pem ssl.cert
cp /etc/letsencrypt/live/mhoff.asperademo.com/privkey.pem ssl.key
cp ssl.* /opt/asperabrowser/
asperabrowser -r
``` 
 
