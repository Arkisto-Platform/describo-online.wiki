Reva can be integrated as a backend to describo via configuration.

The reva configuration is a ui configuration. 

**If you don't have the ui section then the toggle to use reva as a backend will not show in the interface.**

```
{
    "ui": {
        ...
        "services": {
            "reva": [{ "name": "home", "url": "http://reva-gateway:19001/remote.php/webdav/" }]
            ...
        }
    },
    }
}
```

* `name`: whatever you want,
* `url`: the url to the reva instance users should be able to talk to - required.
