Authentication for describo is provided by Okta. The configuration required to use okta as an auth service is defined in the UI configuration as it is all handled by the user interface in the browser.

```
"ui": {
    "login": "okta",
    "services": {
         "okta": {
              "domain": "https://{okta_domain}",
              "clientId": "{okta Client ID}",
              "redirectUri": "http://localhost:9000/okta-login"
          },
          ...
    }
}
```

After you've configured okta as per [the notes](https://github.com/Arkisto-Platform/describo-online/wiki/Setting-up-for-Development#4-create-an-okta-organisation-and-setup-your-application) copy the values for `domain` and `clientId` into the configuration. The value for `redirectUri` should be set to the hostname of your deployment (the value shown is for the development setup).

## Disable Okta authentication

Setting `login: ''` (empty string or false) and removing the okta section from the config file will totally disable okta authentication.
