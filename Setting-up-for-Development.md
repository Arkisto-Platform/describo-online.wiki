# Before you start up the development environment

There are some things you need to do before you can start developing this application:

1. Get Describo UI plugins
2. Register your application with Microsoft
3. Create an Okta organisation and setup your application
4. Create a configuration file

## 1. Get Describo UI plugins

Check out `https://github.com/arkisto-platform/describo-ui-plugins` alongside this folder on your
development machine. You should have a structure like:

```
.../describo-online
.../describo-ui-plugins
```
**It is crucial that these two repo's are sibling folders.**

## 2. Register your application with Microsoft

Follow the documentation at
[https://github.com/arkisto-platform/describo-ui-plugins/tree/master/onedrive](https://github.com/arkisto-platform/describo-ui-plugins/tree/master/onedrive).
Specifically, the section `Setting up Azure`.

## 3. Create an Okta organisation and setup your application

    - Create an account at [developer.okta.com] and log in
    - Create a new `application` (Applications tab at the top, `Add Application`)
    - Choose Single-Page App
    - Name it - whatever you want
    - Base URIs: `http://localhost:9000`
    - Login redirect URIs: `http://localhost:9000/okta-login`
    - Logout redirect URIs: `http://localhost:9000`
    - Grant type allowed: `Authorization Code` and not Implicit

#### Okta session lifetime

By default, an okta session only lasts one hour. To change this do the following

-   navigate to API, Authorization Servers
-   edit your auth server
-   Navigate to Access Policies
-   edit the Default Policy > Default Policy Rule
-   change `Access token lifetime is` to something more sensible like 8 hours
