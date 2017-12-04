# Getting started with React-Fragments for CoreMedia Content as a Service (CaaS)

This guide will get you started in using [*React-Fragments*](https://github.com/CoreMedia/coremedia-headless-client-react) for CoreMedia Content as a Service (CaaS).

## Overview

This sample application showcases the inclusion of CoreMedia Content-Fragments into existing webpages using the Headless-API.

Custom elements in the HTML markup define the fragments to include (see [_index.html_](public/index.html)):

```
<cm-fragment data-id="home.hero" data-show="teaser" data-view="hero" data-params='{"color": "blue", "ctaShow": true}'></cm-fragment>
```

Each of these elements is replaced with a React component at runtime, requesting content data from the Headless Server and rendering it with additional HTML
markup to the page.
