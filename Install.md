This page explains you how to install AkariEngine. (Note: this documentation assumes the use of Ubuntu or Debian, yet procedures should be similar for Windows as well. It has been tested that AkariEngine works on Windows, without any special configurations.)

**Disclaimer** This guide assumes your digital literacy and your prior knowledge of running basic HTTP servers.

## Install nodejs
Although newer versions should also work, AkariEngine has been tested for nodejs-lts. Please consult [nodejs documentation](https://nodejs.org/en/download/package-manager/). It is recommanded that you install nodejs 16.x.

## Install DBMS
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

## Clone the source code
`cd` to any directory that you have write permission, and execute:
```
$ git clone https://github.com/kbmin24/AkariEngine.git
```

Then enter to the folder:
```
$ cd AkariEngine/src
```

## Install dependencies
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

## Create configuration file
AkariEngine requires a configuration file named `LocalSettings.json`, located at the same directory with `src/server.js`. An example configuration file is supplied for you. Copy that file to create a configuration file:
```
$ cp LocalSettings_Example.json LocalSettings.json
```

You then need to open that file with any text editor (`nano`, `vim`, `kate` etc, but Windows Notepad is not recommended). Following are explanations for the fields.

todo

Note that you MUST change `session_secret` field.