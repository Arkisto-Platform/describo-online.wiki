# Owncloud configuration

The owncloud configuration is in two parts: a ui section and an api section. If you don't have the ui section then the toggle to use owncloud as a backend will not show in the interface. However, as part of the oauth transaction happens on the API and requires a `clientSecret` the configuration is defined in the api services section.

```
{
    "ui": {
        ...
        "services": {
            "owncloud": {}
            ...
        }
    },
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

* `name`: whatever you want,
* `url`: the url to owncloud - in development this will be a localhost address
* `internalUrl`: the url to access owncloud inside the docker network from the API. Leave this blank if talking to a real owncloud instance at a routable address
* `clientId`: the id for this oauth service registration in owncloud
* `clientSecret`: the secret for this oauth service registration in owncloud
* `redirectUri`: the location of the callback to redirect to - the host here should be the same as the host in the `url` property
* `oauthAuthoriseEndpoint`: the endpoint to authorize an oauth transaction
* `oauthTokenEndpoint`: the endpoint the API will interact with to exchange an oauth code for an access_token
* `webdavEndpoint`: the webdav endpoint for file interaction