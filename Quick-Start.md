# Quick Start

## Prerequisites

### CoreMedia Headless Server

Configure, install and run the [*CoreMedia Headless Server*](https://github.com/CoreMedia/coremedia-headless-server) with the supplied default configuration.
Import the sample content from server´s workspace into your CoreMedia repository.

### Node.js

You´ll need to have [*Node.js*](https://nodejs.org) >= 6 on your machine. This app doesn´t require the Node.js backend. The Node.js installation is only required for the tooling to develop, test and build the app.

### Yarn

We suggest [*yarn*](https://yarnpkg.com) for dependency management. The CoreMedia React-Fragments repository provides a `yarn.lock` file to create reproducible results by storing exactly which versions of each dependency were installed.

## Installation

Install the needed dependencies:


```bash
yarn install
```

### Configuration

Configure the CoreMedia Headless Server host and port in the appropriate `.env` files using the variable `REACT_APP_API_HOST`.

### `yarn start`

Runs the app in development mode.
Open http://localhost:3000 to view it in the browser.

The page will automatically reload if you make changes to the code.
You will also see the build errors and lint warnings in the console.

### `yarn test`

Runs the test runner in an interactive watch mode.
By default, runs tests related to files changed since the last commit.

[*Read more about testing.*](https://github.com/facebookincubator/create-react-app/blob/master/packages/react-scripts/template/README.md#running-tests)

### `yarn build`

Builds the app for production to the `build` folder.
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.
By default, it also includes a [*service worker*](https://github.com/facebookincubator/create-react-app/blob/master/packages/react-scripts/template/README.md#making-a-progressive-web-app) so that your app loads from local cache on future visits.

Your app is ready to be deployed.

[*Read more about deployment.*](https://github.com/facebookincubator/create-react-app/blob/master/packages/react-scripts/template/README.md#deployment)

## Usage of CM-Fragments

Custom elements in the HTML markup define the fragments to include (see [*index.html*](https://github.com/CoreMedia/coremedia-headless-client-react/blob/master/public/index.html)):

```html
<cm-fragment data-id="home.hero" data-show="teaser" data-view="hero" data-params='{"color": "blue", "ctaShow": true}'></cm-fragment>
```

Each of these elements is replaced with a React component at runtime, requesting content data from the Headless Server and rendering it with additional HTML markup to the page (see [*index.js*](https://github.com/CoreMedia/coremedia-headless-client-react/blob/master/src/index.js)).
