# Advanced Guides

## Project Structure

The project was created using [*Create React App*](http://github.com/facebookincubator/create-react-app) (CRA) and has later been converted to a custom setup.
Below you can see a compact view of the project structure:

```
coremedia-headless-client-react
├── .env
├── .env.production
├── .eslintrc.json
├── .flowconfig
├── .gitignore
├── .prettierrc
├── package.json
├── README.md
├── config
├── flow-typed
├── node_modules
├── public
├── scripts
└── src
```

### `config`

The build is performed by [*webpack*](https://webpack.github.io). The related config files are located inside the `config` directory.

### `flow-typed`

As [*Flow*](https://flow.org/) is being used for static type checking the type definitions of external libraries are located inside the `flow-typed` directory.

### `public`

The `public` directory contains the static page templates `index.html` and `caas.html`. For more information see [*Using the `public` Folder*](https://github.com/facebookincubator/create-react-app/blob/master/packages/react-scripts/template/README.md#using-the-public-folder).

### `scripts`

The npm scripts defined in the `package.json` use the related script files inside the `scripts` directory.

### `src`

The `src` directory contains the JavaScript files of the project where `src/index.js` is the entry point and must exist with exact filename.

All functions used for API calls or related purpose are located inside the `src/backend` folder.

The React components of this project are differentiated between [*presentational and container components*](https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0).
The former are located inside the `src/components/` directory. The `basic` folder contains common presentational components used by the specific components inside the `bricks` folder. The latter are components for certain document types which include one or more different view types.
The `src/container` folder contains an [*error boundary*](https://reactjs.org/blog/2017/07/26/error-handling-in-react-16.html) component as well as the [*higher order component (HOC)*](https://medium.com/@dan_abramov/mixins-are-dead-long-live-higher-order-components-94a0d2f9e750) `Fragment`. The latter renders a matching `brick` based on received props.

The `l18n` folder contains localized strings.

A basic theme and helper functions for styling are located inside the `styles` directory.

## Styling Components

The presentational components are built with [*styled-components*](https://www.styled-components.com) which utilizes tagged template literals to style your components.

The module `src/styles/themes/utils` exports two helper functions for the styled-components.

### Theming

The presentational components have access to a very basic default theme which includes breakpoints and colors. More detailed component theming is done using [*styled-theming*](https://github.com/styled-components/styled-theming), which is declared alongside the relevant components.<br>Feel free to create your own theme and access it in the styled-components. Unless you don´t change the styled-components inside the `src/components` folder your custom theme should contain at least the properties of the provided default theme in `src/styles/themes/default/index.js`.

### Customizing

You may customize the presentational components inside the folder `src/components` to match your CI by editing their CSS rules or their returned React elements. The type definitions for the React components will give you an idea of which data each component may display.

## Creating a new Fragment

The effort to create a new fragment depends on the type. Is it just a new view type of an existing module? Then you just need to create the dedicated presentational component and can skip the other two steps. Otherwise you need to add a configuration and maybe a new query on the Headless Server, too.

### 1. Implement Presentational Component

The presentational component renders the HTML output of a fragment. Extend an existing module by adding a new view type at `src/components/bricks/MODULE_NAME` or add a new module at `src/components/bricks`.
Each presentational component receives props which are being derived from the API call to the Headless Server and the `params` prop of the `Fragment` HOC.

### 2. Create a new Query on the Headless Server

Unless you are creating a new view type of an existing fragment like `Article` or `Teaser` you might need to declare a dedicated [*query on the Headless Server*](https://github.com/CoreMedia/coremedia-headless-server/wiki/Queries) to be accessed via the REST API.

### 3. Add Configuration

For any new module you need to declare the matching configuration of the new fragment in the file `src/containers/Fragment/config.js`. All view types of a fragment share one configuration. So, if you just add a new view type, you don´t need to extend the configuration.

The properties `queryName` and `viewName` are needed for the dedicated [*REST API call to the Headless Server*](https://github.com/CoreMedia/coremedia-headless-server/wiki/REST-API#accessing-content). The property `module` links to the module of the fragment´s dedicated presentational component. The method `createProps` derives the props for the dedicated presentational component from the result of the API call and the `params` prop of the HOC.

```javascript
import * as Teaser from '../../components/bricks/CMTeasable';

/* ... */

const config = {
  teaser: {
    queryName: 'teasables',
    viewName: null,
    module: Teaser,
    createProps: ({ data, params }) => {
      const picture = data.picture || {};
      return {
        url: params.url ? params.url : data.teaserTarget.link,
        pictureLink: picture.link,
        pictureTitle: picture.title,
        pictureAlt: picture.alt,
        title: data.teaserTitle,
        text: data.teaserText,
        params: params,
      };
    },
  },
  /* ... */
};
```

After you completed these steps you can use the new fragment in the same way as the existing ones as described in [*Reference*](Reference.md#fragment).
