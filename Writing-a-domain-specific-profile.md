Describo profiles are a way to limit what your users can describe. By default, Describo makes available all of Schema.org. Often times we don't want to expose all of this to our users so profiles are a way for a community to tell Describo exactly what users are allowed to describe.

Profiles are composed of three main sections:
```
{
    "metadata": {
        "name": "NYINGARN Profile",
        "description": "A profile for the NYINGARN project",
        "version": 0.1
    },
    "classes": {
       ...
    },
    "enabledClasses": [...]
}
```

## Metadata

The metadata section describes this profile. It must have `name,description and version` properties. Name and description can contain free text whilst version must be a number.

## Classes

This section contains class definitions a user can use in their dataset description.

## Enabled Classes

An array of classes that the user can use. Users will not be allowed to create classes other than those in this list.