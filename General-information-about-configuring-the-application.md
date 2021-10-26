Describo Online is driven by a configuration file. Copy the example at [https://github.com/Arkisto-Platform/describo-online/blob/master/configuration/example-configuration.json](https://github.com/Arkisto-Platform/describo-online/blob/master/configuration/example-configuration.json) to get started.

The config file contains two sections: `ui` and `api`. Each section defines configuration for the relevant component: ui or api.

## ui configuration

The ui configuration enables setting:
- `siteName`: the name of the site
- `logo`: a logo to be used - makes sense to leave this as the ro-crate logo
- `login`: "okta" || "". If set to empty string all login capabilities will be disabled
- `maxSessionLifetime`: length of time a user session is active - in seconds
- `maxEntitiesPerTemplate`: the maximum number of entities that can be defined in a crate to be saved as a template
- `services`: configuration required for the enabled services
  - `okta`: configuration required for the okta auth - see [OKTA configuration](okta-configuration) for more information
  - `onedrive`: configuration required to use onedrive as a backend - see [onedrive configuration](Microsoft-OneDrive-configuration) for more information
  - `owncloud`: configuration required to use owncloud as a backend - see [owncloud configuration](Allowing-ownCloud-as-a-backend) for more information
  - `s3`: configuration required to use S3 as a backend - see [s3 configuration](Allowing-S3-as-a-backend-for-describo) for more information
