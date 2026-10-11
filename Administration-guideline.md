This page contains informations concerning managing the wiki.

## Favicon
The favicon is located at `/src/public/favicon.ico`. You can replace this file to change the favicon.
## Permissions
Permissions can be granted by a user with `grant` permission at `/admin/grant`. Following is the list of permissions available.
* `admin`: This permission does not have any function at its own, but it shows that the user with this permission is an admin. Users with this permission will have _(admin)_ sign in their user page. Also, they will be able to enter the admin page(`/admin`). (However, individual admin pages can be accessed without an `admin` permission)
* `block`: block users or ip addresses.
* `grant`: grant users permissions. **Great care should be taken for accounts with this permission.**
* `acl`: Change read/move/edit protection levels. Can also hide specific revisions of the page.
* `purgepage`: purge a page. **Page once deleted cannot be restored.**
* `developer`: allows access to the developer console, available at `/developer`.
* `loginhistory`: view login history of users.
* `bypasscaptcha`: users with this permission do not need to complete cloudflare Turnstile. (Turnstile will still be shown, but they can be ignored)
* `thread`: close/open/move a discussion thread.

## Admin page
This page contains links to admin functions. It can be found at `/admin`.

## Blocking users
When a user misbehaves (e.g. Vandalism), you can block the user. Depending on whether the user is logged in or not, you can block the login user or the ip address.

Note that when you are blocking an IP address, you should block using the [CIDR notation](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing), a notation used to represent a range of IP addresses.

Consider the ip address `127.0.1`. The 'range' that contains it can be represented as:
* `/16`: 127.0.xxx.xxx (0 <= xxx <= 255)
* `/24`: 127.0.0.xxx
* `/32`: 127.0.0.1

When you are unblocking the user/IP, just enter in same username / IP 'range' and choose 'unblock' for the 'block for' field.

Starting AkariEngine v4.1, AkariEngine now supports `IPv6`. You may block any valid IPv6 CIDR range.

## Admin log
The admin log is visible to everyone and contains every actions concerning administration of the wiki, i.e. viewing login history, blocking, etc (except concerning threads). It can be found via `Tools > admin log` or `/adminlog`. Note that admin log is visible to everyone.

## Developer menu
Developer menu is a console to perform some niche operations, such as reindexing pages and generating encrypted passwords. To use the developer menu, head to `/developer`. Type `help` to see the list of available commands.

`developer` permission is required to use the developer menu.

## LocalSettings.json
`LocalSettings.json` is AkariEngine's settings file. Read [[LocalSettings]] for more information.

## (Optional) MeiliSearch
Meilisearch provides efficient, comprehensive full text search to your service. Without Meilisearch, AkariEngine will default to slow LIKE search from your SQL server.

Follow [https://www.meilisearch.com/docs/resources/self_hosting/getting_started/install_locally](Meilisearch website instructions) to install Meilisearch. Then, add the following directive to your `LocalSettings.json`:
```json
"meilisearch": {
    "enabled": true,
    "host": "http://127.0.0.1:(port)",
    "apiKey": "(api key)"
},
```

## (Optional) Redis
Without caching, your AkariEngine server will render a page every single time it loads. Setting up Redis solves this by caching your rendered wikitext. Another benefit is that enabling Redis will allow you to run multiple instances of your server, which is otherwise impossible due to socket issues.
* Note: you will need to configure concurrent servers yourself using pm2. Enabling Redis does not do that by default.

Follow [https://redis.io/docs/latest/operate/oss_and_stack/install/archive/install-redis/](Redis website instructions) to install Redis. Then, add the following directive to your `LocalSettings.json`:
```json
"redis": {
    "enabled": true,
    "host": "redis://127.0.0.1:(port)",
    "password": "(password)"
},
```