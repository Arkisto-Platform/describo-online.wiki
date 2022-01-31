If you've configured your Describo instance to talk to [reva backends](https://github.com/Arkisto-Platform/describo-online/wiki/Allowing-reva-as-a-backend-for-describo) then you can also use them as login endpoints for the describo service. Just set the login property in your configuration to "reva":

```
"ui": {
    "login": "okta",
    ...
}

```