Describo Online is driven by a configuration file. 

If you just need a configuration to get started developing then use the following. This will disable all authentication and allow you to browse your local computer as mounted into the API container.

```
{
    "ui": {
        "siteName": "Arkisto Platform - Describo",
        "logo": "http://www.researchobject.org/ro-crate/assets/img/ro-crate.svg",
        "login": "localhost",
        "services": {
            "localhost": true
        },
        "maxSessionLifetime": "86400",
        "maxEntitiesPerTemplate": "100"
    },
    "api": {
        "port": 8080,
        "periodicProcessInterval": 300,
        "cleanupCollections": { "days": 3 },
        "typeDefinitions": "https://raw.githubusercontent.com/Arkisto-Platform/arkisto-type-definitions/master/types/type-definitions.json",
        "typeDefinitionsLookup": "https://raw.githubusercontent.com/Arkisto-Platform/arkisto-type-definitions/master/types/type-definitions-lookup.json",
        "session": { "lifetime": { "hours": 5 }, "secret": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx" },
        "services": {},
        "applications": []
    }
}
```

If you are setting up a production system with multiple storage providers and authentication, then start from the example at [https://github.com/Arkisto-Platform/describo-online/blob/master/configuration/example-configuration.json](https://github.com/Arkisto-Platform/describo-online/blob/master/configuration/example-configuration.json).
