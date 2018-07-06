Blog config is located in config.json file and has following structure:

```json
{
    "site": {
        "name": "DelogX",
        "subname": "Yet another Markdown based blog"
    },
    "local": {
        "theme": "default",
        "locale": "en_US",
        "list_size": 10,
        "watch_polling": false,
        "time_format": "%Y-%m-%d %H:%M"
    },
    "url_prefix": {
        "post": "/post",
        "page": "/page",
        "post_list": "/list",
        "static": "/static"
    },
    "directory": {
        "post": "posts",
        "page": "pages",
        "static": "static",
        "themes": "themes",
        "plugins": "plugins"
    },
    "static": {
        "css": [],
        "js": []
    },
    "debug": {
        "host": "0.0.0.0",
        "port": 8000
    }
}
```

## Options

| Option | Explanation |
|--------|-------------|
| site.name | Blog name |
| site.subname | Blog slogan |
| local.theme | Blog theme |
| local.locale | Display language |
| local.list_size | How many posts will show in one page |
| local.watch_polling | Use polling observer to detect file changing, only for compatibility purpose |
| local.time_format| Time formating string, documentation [here](https://docs.python.org/3/library/time.html#time.strftime) |
| url_prefix.post | URL endpoint for posts |
| url_prefix.page | URL endpoint for pages |
| url_prefix.post_list | URL endpoint for post lists |
| url_prefix.static | URL endpoint for static files |
| directory.post | Where to store post files |
| directory.page | Where to store page files |
| directory.static | Where to store static files |
| directory.themes | Where to store themes |
| directory.plugins | Where to store plugins |
| static.css | URLs of css files should import manully |
| static.css | URLs of javascript files should import manully |
| debug.host | Listening address when running debug.py |
| debug.port | Listening port when running debug.py |
