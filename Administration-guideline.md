This page contains informations concerning managing the wiki.
## favicon
The favicon is located at `/src/public/favicon.ico`. You can replace this file to change the favicon.
## Permissions
Permissions can be granted by a user with `grant` permission at `/admin/grant`. Following is the list of permissions available.
* `admin`: This permission does not have any function at its own, but it shows that the user with this permission is an admin. Users with this permission will have _(admin)_ sign in their user page. Also, they will be able to enter the admin page(`/admin`). (However, individual admin pages can be accessed without an `admin` permission)
* `block`: block users or ip addresses.
* `grant`: grant users permissions. **Great care should be taken for accounts with this permission.**
* `acl`: Change read/move/edit protection levels. Can also hide specific revisions of the page.
* `deletepage`: delete a page. **Page once deleted cannot be restored.**
* `deletefile`: delete a file.
* `developer`: this permission currently does not have any function.
* `loginhistory`: view login history of users.
* `bypasscaptcha`: users with this permission do not need to fill in CAPTCHA. (CAPTCHAs will still be shown, but they can be ignored)
* `thread`: close/open/move a discussion thread.

## Admin page
This page contains links to admin functions. It can be found at `/admin`.

## Blocking users
When a user misbehaves (e.g. Vandalism), you can block the user. Depending on whether the user is logged in or not, you can block the login user or the ip address.

Note that when you are blocking an IP address, you should block using the [CIDR notation](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing), a notation used to represent a range of IP addresses.

Let's say we are looking at the ip address `127.0.1`. The 'range' that contains it can be represented as:
* `/16`: 127.0.xxx.xxx (0 <= xxx <= 255)
* `/24`: 127.0.0.xxx
* `/32`: 127.0.0.1

When you are unblocking the user/IP, just enter in same username / IP 'range' and choose 'unblock' for the 'block for' field.

## Admin log
The admin log is visible to everyone and contains every actions concerning administration of the wiki, i.e. viewing login history, blocking, etc (but not anything concerning threads). It can be found via `Tools > admin log` or `/adminlog`.