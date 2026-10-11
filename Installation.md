This page explains you how to install AkariEngine.

## Installing nodejs
Although newer versions should also work, ***AkariEngine was tested on Nodejs v24.12.0***. Please consult [nodejs documentation](https://nodejs.org/en/download/package-manager/). 

## Cloning the repository
First, clone the repository:

```bash
$ git clone https://github.com/kbmin24/AkariEngine.git
```

## Installing DBMS
AkariEngine supports `sqlite3` and `mariadb`. You need to install one of them. Although either of them can be used, it is recommended that you use sqlite3 if you are not familiar with `mariadb`.

**EITHER**
```
# apt install mariadb-server
```

**OR**
```
# apt install sqlite3
```
If you installed `mariadb`, create a new database account and a database accessible from the new account.

### Installing backend
First, install a compatible DB connector.

Then install all dependencies:
```bash
$ npm i
```

## Creating configuration file
AkariEngine requires a configuration file named `LocalSettings.json`, located at the same directory with `src/server.js`. An example configuration file is supplied for you. Copy that file to create a configuration file:
```
$ cp LocalSettings_Example.json LocalSettings.json
```

You then need to open that file with any text editor (`nano`, `vim`, `kate` etc, but Windows Notepad is not recommended). Read [[LocalSettings]] to learn more about this file. 

## Installing Frontend
First, head to the frontend directory.
```bash
$ cd ../frontend/
```

Then, install all dependencies:
```bash
$ npm i
```

Then build the project.

```bash
$ npm run build
```

## Setting up pm2
There are many ways to run the server, but using `pm2` is recommended. First install `pm2`:
```bash
$ sudo npm i pm2
```
Then create `ecosystem.config.cjs` and include:
```js
let path = require('path')
module.exports = {
  apps: [{
      name: 'akari-backend',
      cwd: path.join(__dirname, 'AkariEngine'),
      script: './server.js',
      exec_mode: 'fork',
      instances: 1,
      env: {
        NODE_ENV: 'production'
      }
    },
    {
      name: 'akari-frontend',
      cwd: path.join(__dirname, 'AkariEngine/frontend'),
      script: './.output/server/index.mjs',
      exec_mode: 'cluster',
      instances: 'max',
      env: {
        NODE_ENV: 'production',
        HOST: '127.0.0.1',
        PORT: '3000'
      }
    }
  ]
}
```
configure cwd to fit your needs.

Then start the frontend using
```bash
$ pm2 start ecosystem.config.cjs
```


**Note**: Note how the backend only receives one thread. This is generally a bad practice, but is needed here because allocating more than one threads will break parts of the website using `socket.io`, such as the discussions page. To resolve this, you may [[Install Redis|Administration guideline]] and allocate multiple threads to backend again.


## Making pm2 persistant
In order to make pm2 reload on system reboot, run
```bash
$ pm2 startup
```
and execute the command it outputs.

Then, run
```bash
$ pm2 save
````
for it to capture the processes currently running.

## Creating Reverse Proxy
Since there are two services running, we need a reverse proxy to route the traffic. Configure your reverse proxy so that it routes `/lib` and `/socket.io/` to the backend, where `/socket.io/` gets Websocket upgrade. Route rest of the traffic to the backend. Rest of the proxy is handled by the frontend.

Example configuration (Apache httpd):
```xml
RewriteEngine On
RewriteCond %{HTTP:Upgrade} =websocket [NC]
RewriteCond %{HTTP:Connection} upgrade [NC]
RewriteRule ^/socket\.io/(.*) ws://127.0.0.1:2000/socket.io/$1 [P,L]
ProxyPass        /lib/       http://127.0.0.1:2000/lib/
ProxyPassReverse /lib/       http://127.0.0.1:2000/lib/s/
ProxyPass        /socket.io/ http://127.0.0.1:2000/socket.io/
ProxyPassReverse /socket.io/ http://127.0.0.1:2000/socket.io/
ProxyPass        /           http://127.0.0.1:3000/
ProxyPassReverse /           http://127.0.0.1:3000/
```

Or for Caddy:
```
wiki.example.com {
    @static path /socket.io /socket.io/* /css/* /lib/*
    reverse_proxy @static localhost:2000
    reverse_proxy localhost:3000
}
```

## Creating Admin account
Head to `https://wiki.example.com/signup` to create an admin account. First user to join the wiki will be given `admin` and `grant` permission.

You might opt to give more permission to the Admin account. In such case, head to `/admin/grant` to grant further permission.

## End of Setup
Your setup is now complete. Please consult the [[Administration Guideline]].

Please note that, until you make the first edit, errors will be shown from the console as `RecentChanges` feature does not work correctly if there is no edit at all. The issue will be rectified as you make the first edit.