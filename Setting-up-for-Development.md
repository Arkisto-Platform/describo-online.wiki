There are some things you need to do before you can start developing this application:

1. Get Describo UI plugins
2. Get Owncloud w/ describo plugin app
3. Register your application with Microsoft
4. Create an Okta organisation and setup your application
5. Create a configuration file

## 1. Get Describo UI plugins

Check out `https://github.com/arkisto-platform/describo-ui-plugins` alongside this folder on your
development machine. You should have a structure like:

```
.../describo-online
.../describo-ui-plugins
```
**It is crucial that these two repo's are sibling folders.**

## 2. Get Owncloud w/ describo plugin app

Describo can use owncloud as a backend. To develop with this you'll need [https://github.com/Sciebo-RDS/oc-describo](https://github.com/Sciebo-RDS/oc-describo).

## 3. Register your application with Microsoft

Follow the documentation at
[https://github.com/arkisto-platform/describo-ui-plugins/tree/master/onedrive](https://github.com/arkisto-platform/describo-ui-plugins/tree/master/onedrive).
Specifically, the section `Setting up Azure`.

## 4. Create an Okta organisation and setup your application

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

## 5. Create a configuration file

Follow the documentation at [configuring the application](General-information-about-configuring-the-application).