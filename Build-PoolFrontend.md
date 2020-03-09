
### Building on Linux

**I highly recommend to use Ubuntu 18.04 LTS.**

Dependencies:

  * nodejs >= 4 LTS
  * nginx


### Building Vnscoin Mining PoolFrontend

Install nodejs. I suggest using LTS version >= 4.x from https://github.com/nodesource/distributions or from your Linux distribution or simply install nodejs on Ubuntu Xenial 18.04.
```shell script
sudo apt-get install nodejs
sudo apt-get install npm
```
Clone project

    git clone https://github.com/sammy007/open-ethereum-pool.git

The frontend is a single-page Ember.js application that polls the pool backend API to render miner stats.

    cd www

Change <code>ApiUrl: '//example.net/'</code> in <code>www/config/environment.js</code> to match your domain name. Also don't forget to adjust other options.

        APP: {
          // API host and port
          ApiUrl: '//<your_backend_server_ip:port>/',
    
          // HTTP mining endpoint
          HttpHost: 'http://<your_backend_server_ip>',
          HttpPort: 18888,
    
          // Stratum mining endpoint
          StratumHost: '<your_backend_server_ip>',
          StratumPort: <port>,
    
          // Fee and payout details,change by yourself
          PoolFee: '5%',
          PayoutThreshold: '1 vns',
    
          // For network hashrate (change for your favourite fork)
          BlockTime: 14.4
        }
      };    

Then the terminal execute the following command:
```shell script
    npm install -g ember-cli@2.9.1
    npm install -g bower
    npm install
    bower install
    ./build.sh
```
#### Install nginx. 
```shell script
$ sudo apt-get install nginx
$ nginx -v 
nginx version: nginx/1.14.0 (Ubuntu)
```
Configure nginx to serve API on <code>/api</code> subdirectory.
Configure nginx to serve <code>www/dist</code> as static website.

#### Serving API using nginx
please create nginx Configuration file in /etc/nginx/conf.d/,and if you use port 80 to provide web server,you should comment one sentence conf in nginx.conf
```shell script
$ cd /etc/nginx && sudo vi nginx.conf
```
add '#' before this sentence "include /etc/nginx/sites-available/*;",and input ':wq' to write and quit .

Create an upstream for API: 
if pool backend and pool frontend are deploy on the same server,the upstream setting like the following

    upstream api {
        server 127.0.0.1:8080;//server localhost:port
    }
if pool backend and pool frontend are deploy separately,the upstream setting like the following

    upstream api {
            server <backend_server_ip:port>;//like server 12.34.56.78:8888
    }

and add this setting after <code>location /</code>:

    location /api {
        proxy_pass http://api;
    }
so the nginx Configuration file like the following
```nginx conf
upstream api {
    server 123.45.67.89:8080;
}
server {
        listen 80;
        listen [::]:80;
        root /home/ubuntu/poolFrontend/www/dist/;

        # Add index.php to the list if you are using PHP
        index index.html index.htm;

        server_name <your_frontend_domainName>;# server_name vnspool.org

        location / {
          try_files $uri $uri/ =404;
        }

        location /api {
           proxy_pass http://api;
        }
}
```

### start nginx server :
```shell script
sudo service nginx start
```
if you have start the nginx,please reload the nginx configuration
```shell script
sudo nginx -t
sudo nginx -s reload
```
you can see you website at http://frontend_server_ip:port or <your_frontend_domainName>

### Note
if you website didn't displays normally，and the browser'console show Error: Could not find module intl-format-cache/memoizer imported from intl-format-cache/index.vendor-xxx.js
you should download 2 js file from [intl-format-cache](https://github.com/formatjs/intl-format-cache/tree/v2.1.0/src).Then
put es5.js and memoizer.js into src and lib of intl-format-cache module inside node_modules.Then building project again.
```shell script
./build.sh
```
You fix the above error if the size of your generated vendor-xxx.js is 605.71 KB.

See you website at http://frontend_server_ip:port or <your_frontend_domainName> again.
