`LocalSettings.json` is a JSON file located at the root of the wiki directory, defining core wiki settings. The fields are:

* `appname`: Name of the wiki.
* `port`: port to be used by the nodejs process, **not** the port to be used by the load balancer. The frontend will automatically read this value.
* `licence`: String representing the licence to be used in your wiki.
* `session_secret`: password to encrypt your sessions. you **MUST** change this into arbitrary string.
* `adminEmail`: Email to be displayed at footer.
*  `turnstile_enabled`: If true, use Cloudflare Turnstile to combat brute force attacks. If enabled, `turnstile_sitekey` and `turnstike_secretkey` must be present.
* `database`: A section concerned with databases.
    * `type`: **EITHER** `mariadb` **OR** `sqlite`(without 3). It must match the type of database you are going to use.
    * Other subsections are self-explanatory.
    * If you are using `mariadb`, you need to remove `sqlite_options` section, and if you are using `sqlite`, you should remove `mariadb_options` section.
    * If you are using `sqlite`, the `storage` property is **relative to the directory of `server.js`**(i.e. `src/`). Also, as long as you have a write permission to that directory, the engine will create the file for you.
* `meilisearch`: If enabled, use meilisearch for full text search. If you enable this in the middle, make sure to use `REINDEX` command in the developer console to populate index.
    * `enabled`: whether to enable meilisearch.
    * `host`: Include protocol and port.
    * `apiKey`
* `upload_types`, `upload_mimes`: Allowed filenames and file MIMEs for upload. You might want to add `pdf` for private wikis.
* `upload_maxsize_mb`: Max allowed size in mb.
* `privacyPolicy`, "termsOfService": relative link to HTML files containing privacy policy and TOS.
* `security.allowedIframeHosts`: Use the default value unless absolutely needed.
* `extensions`: list of extensions, present in the `extensions/` directory, to use in the backend.
* `defaultLocale`: fallback locale to use when the user does not set their langauge preferences.
* `isPrivate`: If enabled, the wiki will be in private mode, meaning signup is disabled and all routes need login.