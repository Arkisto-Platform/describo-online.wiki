# Owncloud configuration

The owncloud configuration is in two parts: a ui section 
```
{
    "ui": {
        ...
        "services": {
            "onedrive": {
                "clientId": "{microsoft client id}",
                "tenantId": "{tenant id}",
                "redirectUri": "http://localhost:9000/onedrive-callback"
            },
            ...
        }
    }

    "api": {
        ....
        "services": {
            "owncloud": [
                {
                    "name": "{ the name of your owncloud }",
                    "url": "http://localhost:8000",
                    "internalUrl": "http://owncloud_server:8080",
                    "clientId": "{ the client id for this app to use with oauth }",
                    "clientSecret": "{ the client secret for this app to use with oauth }",
                    "redirectUri": "http://localhost:9000/owncloud-callback",
                    "oauthAuthoriseEndpoint": "/index.php/apps/oauth2/authorize",
                    "oauthTokenEndpoint": "/index.php/apps/oauth2/api/v1/token",
                    "webdavEndpoint": "/remote.php/dav"
                }
            ]
        },
    }
}
```

After you've setup onedrive as per [the notes](Setting-up-for-Development#3-register-your-application-with-microsoft) copy the values for `clientId` and `tenantId` into the configuration. The value for `redirectUri` should be set to the hostname of your deployment (the value shown is for the development setup).