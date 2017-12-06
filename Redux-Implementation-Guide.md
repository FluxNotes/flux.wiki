# Redux Implementation Guide

## Purpose
The purpose of this guide is to create a living document for conversion of Flux Notes from React to React+Redux.

## Redux
Slides for Redux for people who now React to follow.

## Tasks
The following tasks will need to be performed to successfully refactor Flux Notes to use Redux.
1. * [ ] Install `redux`, and `react-redux` libraries
2. * [ ] Reorganize and update directory structure for Redux
3. * [ ] Refactor `src/apps/AppManager.jsx` and `src/App.jsx` into single `routes.js` file
4. * [ ] Set up redux store


## Task Descriptions
### 1. Install redux, and react-redux libraries
`$ yarn add --save redux react-redux`

### 2. Reorganize and update directory structure for Redux
Since Redux is just a data store library, it has no direct opinion on how your project should be structured. However, most Redux developers tend to the following pattern.

* [ ] Create the following folders under `src/`: `actions`, `components`, `containers`, `reducers`, `styles`, `store`, and `utils`
* [ ] Move `src/apps/LandingPage.jsx` to `src/components/LandingPage.js` and update imports
* [ ] Move `src/apps/FullApp.jsx` to `src/containers/FullApp.js` and update imports
* [ ] Move `src/apps/SlimApp.jsx` to `src/containers/SlimApp.js` and update imports

```
src/
├── actions/
├── components/
|   ├── LandingPage.js
├── containers/
|   ├── FullApp.js
|   └── SlimApp.js
├── reducers/
|   └── index.js
├── styles/
|   └── app.scss
├── store/
|   └── configureStore.js
├── utils/
|   └── tbd.js
├── routes.js (step 3)
└── index.js
```

### 3. Refactor `src/apps/AppManager.jsx` and `src/App.jsx` into single `src/routes.js` file
Redux and React Router convention is to keep route logic in a single file in `src/routes.js` to handle routing. Doing so will get rid of `React.createElement` which is deprecated in React 15.5 and will be removed in 16.

* [ ] Move `src/analyticsTracker/WithTracker.jsx` to `src/components/WithTracker.js`
* [ ] Create `src/routes.js` file to handle routes (see example below)
* [ ] Create `src/components/Root.js` file to use new routes file (see example below)
* [ ] Update `src/index.js` file to use new Root component (see example below)
* [ ] Move any props from `src/apps/AppManager.jsx` into appropriate `FullApp` or `SlimApp` container and update imports
* [ ] Update any remaining imports and verify routing works and all tests pass
* [ ] Delete `src/Apps.jsx` and `src/apps/AppManager.jsx` files

Example `routes.js`:
```js
import React from 'react';
import { Route } from 'react-router';

import WithTracker from './components/WithTracker';
import App from './components/App';
import LandingPage from './components/LandingPage';
import FullApp from './containers/FullApp';
import SlimApp from './containers/SlimApp';

export default (
  <Route component={App}>
    <Route exact path="/" component={WithTracker(LandingPage)} />
    <Route path="/patient" component={WithTracker(FullApp)} />
    <Route path="/patina" component={WithTracker(SlimApp)} />
  </Route>
);
```

Example `src/components/Root.js`:
```js
import React from 'react';
import PropTypes from 'prop-types';
import { Provider } from 'react-redux';
import routes from '../routes';
import { Router, browserHistory } from 'react-router';

const Root = (props) => {
  const { store } = props;

  return (
    <Provider store={store} className="root">
      <div>
        <Router history={browserHistory} routes={routes} />
      </div>
    </Provider>
  );
};

Root.propTypes = {
  store: PropTypes.object.isRequired
};

Root.displayName = 'Root';

export default Root;
```

Example `srcs/index.js`:
```js
import 'babel-polyfill';
import React from 'react';
import { render } from 'react-dom';

import Root from './components/Root';
import configureStore from './store/configureStore';
import './styles/app.scss';

const store = configureStore();

window.store = store;

render(
  <Root store={store} />,
  document.getElementById('root')
);
```

### 4. Set up redux store
* [ ] Add `redux-promise-middleware` (to handle middleware), `redux-thunk` (to handle async actions), and `redux-logger` (to handle logging) libraries
* [ ] Implement `configureStore.js` (see example below)
* [ ] Set up enhancers for [Redux DevTools](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwiGkPT2kPbXAhWCc98KHfGrBVoQFggnMAA&url=https%3A%2F%2Fchrome.google.com%2Fwebstore%2Fdetail%2Fredux-devtools%2Flmhkpmbekcpmknklioeibfkpmmfibljd%3Fhl%3Den&usg=AOvVaw0nx2UHMZL6wwwf2BNRTg5T) (see example below)

Example `src/store/configureStore.js`:
```js
import { createStore, applyMiddleware, compose } from 'redux';
import promiseMiddleware from 'redux-promise-middleware';
import thunkMiddleware from 'redux-thunk';
import logger from 'redux-logger';
import rootReducer from '../reducers';

export default function configureStore(initialState) {
  let middleware = applyMiddleware(
    promiseMiddleware(),
    thunkMiddleware,
    logger()
  );

  const composeEnhancers = window.__REDUX_DEVTOOLS_EXTENSION_COMPOSE__ || compose;
  let store = createStore(rootReducer, initialState, composeEnhancers(middleware));

  return store;
}
```