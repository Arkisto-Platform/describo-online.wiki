Describo Online can function in a mode where authentication is effectively delegated to another
service. In this mode, okta auth is bypassed for a given session. 

```
{
    api: {
        "applications": [
            {
                "name": "{ the name of your application }",
                "secret": "{ a secret shared between describo and your application",
                "postCrateTo": {
                    "url": "https://{your url}",
                    "headers": { "Authorization": "Bearer yyy", "Content-Type": "application/json" }
                }
            }
        ]
    }
}
```

This works as follows:

-   Set up an entry for your service in the configuration file under `api/applications`. This must
    be an array of objects each with a key `name` set to the full qualified domain name of the
    service and a key `secret` set to some long, random string.
-   In order to bypass okta, your service must first POST to `https://{describo-online}/api/session/application` a JSON object `containing a name and an email`.
    -   The POST must set the header `Authorization: Bearer {your secret as defined in the configuration}`
    -   The POST must set the header `"Content-Type": "application/json"`
-   **See the test `it should be able to create a session and login - bypassing okta auth` @ [api/src/routes/index.spec.js](https://github.com/UTS-eResearch/describo-online/blob/master/api/src/routes/index.spec.js#L48) for an example.**
-   If successful, a `session identifier` will be returned from describo online. Call describo-online inside an iframe as `https://{describo-online}/application?sid={sessionId}`. From that point on the session id will be used to identify the currently logged in user bypassing all okta authentication.
-   The application secret is not stored in the DB so it can be changed at anytime by changing in the configuration file and restarting describo online.

## Getting data back from Describo into your application

Describo can POST the crate back to your application whenever it saves the data back to disk. To configure this capability add a section `postCrateTo` into your application configuration as per the example. Set the headers section as your service requires them - Describo will use them as is.

## Testing this out

There is a file called [test-iframe-mode.html](https://github.com/Arkisto-Platform/describo-online/blob/master/test-iframe-mode.html) that you can use to test out this capability. Configure describo to allow an external party to create a session then copy the session id into line 10 of the file (update the value of the Authorization header). Be sure to change the host in line 7 to the URL of your service. Then, start an nginx container in this folder viz:

```
docker run -it  --rm  -v $PWD:/usr/share/nginx/html:ro -p 8080:80 nginx:latest
```

Finally, open [http://localhost:8080/test-iframe-mode.html](http://localhost:8080/test-iframe-mode.html) in your browser. If all is well describo should load into an iframe.