***WARNING: THIS PAGE IS OUTDATED.***

This page explains you how to install AkariEngine. (Note: this documentation assumes the use of Ubuntu or Debian, yet procedures should be similar for Windows as well. It has been tested that AkariEngine works on Windows, without any special configurations.)

**Disclaimer** This guide assumes your digital literacy and prior knowledge of running basic HTTP servers.

## Installing nodejs
Although newer versions should also work, AkariEngine has been tested for nodejs-lts. Please consult [nodejs documentation](https://nodejs.org/en/download/package-manager/). It is recommanded that you install nodejs 18.x.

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

### Mariadb specific instructions
You then need to create a blank database and a new account which has access to that database.

## Cloning the source code
`cd` to any directory that you have write permission, and execute:
```
$ git clone https://github.com/kbmin24/AkariEngine.git
```

Then enter to the folder:
```
$ cd AkariEngine/src
```

## Installing dependencies
Install dependencies:
```
$ npm i
```

You also need to install DB connectors depending on your choice of DBMS.

**EITHER**
```
$ npm i mariadb --save
```

**OR**
```
$ npm i sqlite3 --save
```

## Creating configuration file
AkariEngine requires a configuration file named `LocalSettings.json`, located at the same directory with `src/server.js`. An example configuration file is supplied for you. Copy that file to create a configuration file:
```
$ cp LocalSettings_Example.json LocalSettings.json
```

You then need to open that file with any text editor (`nano`, `vim`, `kate` etc, but Windows Notepad is not recommended). Following are explanations for the fields.

* `appname`: Name of the wiki.
* `port`: port to be used by the nodejs process, **not** the port to be used by the load balancer.
* `ssl`: `true` means `ssl` is meant to be enabled via load balancer, and `false` means that it is not meant to be enabled. Setting it to `true` enables `secure` option of the session cookie.
* `dateTimeFormat`: Format for date and time. Please look at ['Year, month, and day tokens' section of `moment.js` documentation](https://momentjs.com/docs/#/parsing/string-format/).
* `licence`: String representing the licence to be used in your wiki.
* `session_secret`: password to encrypt your sessions. you **MUST** change this.
* `adminEmail`: Email to be displayed at footer.
* `database`: A section concerned with databases.
    * `type`: **EITHER** `mariadb` **OR** `sqlite`(without 3). It must match the type of database you are going to use.
    * Other subsections are self-explanatory.
    * If you are using `mariadb`, you need to remove `sqlite_options` section, and if you are using `sqlite`, you should remove `mariadb_options` section.
    * If you are using `sqlite`, the `storage` property is **relative to the directory of `server.js`**(i.e. `src/`). Also, as long as you have a write permission to that directory, the engine will create the file for you.
* `privacyPolicy`: link to the privacy policy page. It will be visible in the signup page.
* `specialPages`: These are entries for the footer.

Also, please head to src/view/head.ejs and fill in gtag keys, etc. If they are not applicable to you, you can safely remove those lines.

## Create uploads folder
Please create 'uploads' folder inside `/src/public`.

## Starting the server
Start the server:

```
$ npm start
```

Then open `localhost:(your port)` to access the server. You will see the webpage, but with a message 'The page requested is not found. Would you like to create one?'; click 'create one', put some contents for the main page, and save it after filling in the CAPTCHA.

## Granting permission to the admin user
You need to manually grant permission to the admin user. Even though a web interface exists for this, you need to grant it manually at the first place to the admin user.

The best way to do this is giving only `grant` permission (a permission that can **grant** permission to other user, or even himself/herself) manually, and then granting rest of the permissions using the web interface.

One can manually grant a permission by manually manipulating the DB. You can create a record in the `permissions(id, username, perm, givenby, createdAt, updatedAt)` table, with `username` as your username, `perm` as `grant`, `id` as `0`(`id` here serves as a counter, not the username), `givenby` as a blank string(`""`), `createdAt` and `updatedAt` as `0`.

Following SQL query illustrates how this can be achieved using sqlite3 (it should be similar for MySQL). Note that some values may be different from your setup.

```
$ sqlite3 db.sqlite
sqlite3> INSERT INTO permissions VALUES(0,'Admin','grant','','2026-02-08 13:54:00','2026-02-08 13:54:00');
```

Then, you need to grant other permissions via web UI. Open up `(server address):(port)/admin/grant`, type your name in, and then grant every permissions (or the ones if you want, but **do** grant `admin`). **YOU MUST NOT REMOVE `grant` PERMISSION FROM YOURSELF UNLESS YOU HAVE GRANTED TO SOMEONE ELSE.** If you accidentally removed it from yourself, you need to undergo the process illustrated in this section again.

## (Optional) Reverse Proxy
If you want to setup a reverse proxy, it is advised to use the following settings (written in `nginx`):
```
location /
        {
                add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
                add_header X-Frame-Options "SAMEORIGIN";
                add_header X-Content-Type-Options "nosniff";
                add_header X-XSS-Protection "1; mode=block";
                add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline' cdnjs.cloudflare.com; style-src 'self' 'unsafe-inline' cdnjs.cloudflare.com; img-src 'self' blob: data:; font-src 'self' cdnjs.cloudflare.com; media-src youtube.com *.youtube.com youtube-nocookie.com *.youtube-nocookie.com; object-src 'none'; frame-src youtube.com *.youtube.com youtube-nocookie.com *.youtube-nocookie.com; frame-ancestors 'none'; form-action 'self'; base-uri 'self'";
                proxy_set_header X-Forwarded-Proto $scheme;
                proxy_set_header X-Forwarded-For $remote_addr;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header Host $http_host;
                proxy_set_header X-NginX-Proxy true;
                proxy_pass http://127.0.0.1:(your port)/;
                proxy_redirect off;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection "upgrade";
        }
```

## End of Setup
Your setup is now complete. Please consult the [[Administration Guideline]].

Please note that, until you make the first edit, errors will be shown from the console as `RecentChanges` feature does not work correctly if there is no edit at all. The issue will be rectified as you make the first edit.