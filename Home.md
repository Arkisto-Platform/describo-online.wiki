# Describo Online

Describo Online is a tool to describe folders of content as [Research Object Crates](https://www.researchobject.org/ro-crate/).

This wiki describes how to develop, configure and use this application.

## Conceptual Overview

![Describo conceptual overview](https://user-images.githubusercontent.com/2639995/170394920-d0d91c57-3f25-4311-b152-06625dbfde24.jpg)

The schematic above is a conceptual overview of Describo. Describo is an application that allows a user to create Research Object Crates on backend storage systems. Describo manages the data in a database and the data is sync'ed back to the storage on every change so the database can be completely wiped and no data is lost. An RO Crate in a folder on some storage is loaded into the database as required if it's not already there.

Users authenticate to Describo via a number of methods. And once authenticated to describo, they can log into a storage provider if the administrator of describo allows them to access that provider.  

## Configuring the application

* [Setting up the configuration](General-information-about-configuring-the-application)

### Setting up authentication providers
* [okta configuration](OKTA-configuration)
* [reva configuration](Reva-configuration)
* [Localhost configuration](Localhost-authentication)

### Setting up backends
* [Microsoft OneDrive configuration](Microsoft-OneDrive-configuration)
* [Allowing ownCloud as a backend](Allowing-ownCloud-as-a-backend)
* [Allowing S3 as a backend](Allowing-S3-as-a-backend-for-describo)
* [Allowing Reva as a backend](Allowing-reva-as-a-backend-for-describo)
* [Allowing the localhost backend](Allowing-localhost-as-a-backend)

### Integrating Describo into other services
* [Integrating describo online into an external service](Integrating-Describo-Online-into-another-service)
* [Integrating describo online into owncloud](Integrating-Describo-Online-into-owncloud)
* [Setting up an S3 backend session from an external service](Setting-up-an-S3-backend-session-from-another-application)
* [Disabling profile and resource changes](Disabling-profile-and-resource-changes)

## Profiles - for Describo administrators

* [Writing a domain specific profile](Writing-a-domain-specific-profile)
* [Testing your profile](Testing-your-profile)
* [Deploying your profile](Deploying-your-profile)

## Developers

* [Setting up for development](setting-up-for-development)
* [Starting the development environment](starting-the-development-environment)
* [Running the API tests in watch mode](running-the-API-tests-in-watch-mode)
* [Updating type definitions](Updating-type-definitions)
* [Building production containers](building-production-containers)

## Production users

* [Deploying describo online into production](Deploying-describo-online-into-production)