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

**EITHER**
```
$ npm i mariadb --save
```

**OR**
```
$ npm i sqlite3 --save
```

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


### Starting the server
There are many ways to run the server, but using `pm2` is recommended. First install `pm2`:
```bash
$ sudo npm i pm2 --save
```
Then start the frontend:
```
$ pm2 start server.js
```

Verify that the backend works by heading to `http://localhost:YOUR_BACKEND_PORT/api/w/FrontPage`. This should give you an error JSON.

**Warning**: Allocating more than one threads will break parts of the website using `socket.io`, such as the discussions page. Alternatively, you may [[Administration-guideline|Install Redis]] and allocate multiple threads.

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

### setting up pm2
As in the backend, set up `pm2`. Create `ecosystem.config.cjs` and include:
```js
module.exports = {
  apps: [
    {
      name: 'AkariFrontend',
      exec_mode: 'cluster',
      instances: 'max',
      script: './node_modules/nuxt/bin/nuxt.mjs',
      args: 'start'
    }
  ]
}
```

Then start the frontend using
```bash
$ pm2 start ecosystem.config.cjs
```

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

## Creating Admin account
Head to `https://wiki.address/signup` to create an admin account. First user to join the wiki will be given `admin` and `grant` permission.

You might opt to give more permission to the Admin account. In such case, head to `/admin/grant` to grant further permission.

## End of Setup
Your setup is now complete. Please consult the [[Administration Guideline]].

Please note that, until you make the first edit, errors will be shown from the console as `RecentChanges` feature does not work correctly if there is no edit at all. The issue will be rectified as you make the first edit.