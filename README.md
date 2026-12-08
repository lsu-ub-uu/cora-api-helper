# Cora API helper

This is a web client that helps a user visualize the metadata of a Cora system (such as DiVA and Alvin), for the purpose of integrating with the Cora REST API.

It is a Single-page-application (SPA) implemented in pure JavaScript with zero run-time dependencies and no build step.

## Deployment

A Docker image for deploying the app can be found here: https://github.com/lsu-ub-uu/cora-docker-api-helper

Note: Deployment assumes the web server is configured to handle SPA URL rewriting, redirecting all requests to `index.html` for client-side routing.

## Local development

### Install dev dependencies

`npm install`

### Run tests

`npm test`

### Run eslint

`npm run lint`

### Run dev server

`npm start`

Use search param api-url to override Cora API URL during local development. (E.g http://localhost:8000?api-url=https://pre.diva-portal.org/rest)
