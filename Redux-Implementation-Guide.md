# Redux Implementation Guide

## Purpose
The purpose of this guide is to create a living document for conversion of Flux Notes from React to React+Redux.

## Documents
[Redux Training Slides](https://communityshare.mitre.org/sites/SHRO/Shared%20Documents/04%20-%20Flux%20Notes/20171208-redux-training.pptx?d=w8a89a973135c47f9aeeecd679f798181)

[Redux Architecture Chart](https://communityshare.mitre.org/sites/SHRO/Shared%20Documents/04%20-%20Flux%20Notes/Redux/FluxNotes%20Redux%20Chart.pdf?d=w39f2475f910945e88a5cb6c3a77adcff) (as of 2017.12.14)

## Questions/Inconsistencies to Consider:
* What to do with all the data models and classes - should we convert them to prop types?
* What to do with `lib` files - should they be separated or included in the app?

## Tasks
The following tasks will need to be performed to successfully refactor Flux Notes to use Redux.
1. * [x] Install `redux`, and `react-redux` libraries
2. * [x] Reorganize and update directory structure for Redux
3. * [ ] Set up routes, Root component, store, and root reducer
4. * [ ] Refactor `FullApp` and `SlimApp` as Redux containers
5. * [ ] Refactor remaining app files by recommended group below

## Task Descriptions
### 1. Install redux, and react-redux libraries
`$ yarn add --save redux react-redux`

### 2. Reorganize and update directory structure for Redux
Since Redux is just a data store library, it has no direct opinion on how your project should be structured. However, most Redux developers tend to the following pattern.

* [x] Create the following folders under `src/`: `actions`, `components`, `containers`, `reducers`, `styles`, `store`, and `utils`
* [x] Move `src/apps/LandingPage.jsx` to `src/components/LandingPage.js` and update imports
* [x] Move `src/apps/FullApp.jsx` to `src/containers/FullApp.js` and update imports
* [x] Move `src/apps/SlimApp.jsx` to `src/containers/SlimApp.js` and update imports

```
src/
├── actions/
├── components/
|   ├── LandingPage.js
|   └── Root.js (create in step 3)
├── containers/
|   ├── FullApp.js
|   └── SlimApp.js
├── reducers/
|   └── index.js (create in step 3)
├── styles/
|   └── app.scss
├── store/
|   └── configureStore.js
├── utils/
|   └── tbd.js
├── routes.js (create in step 3)
└── index.js
```

### 3. Set up routes, Root component, store, and root reducer

* [x] Move `src/analyticsTracker/WithTracker.jsx` to `src/components/WithTracker.js`
* [x] Create `src/routes.js` file to handle routes (see example below)
* [x] Create `src/components/Root.js` file to use new routes file (see example below)
* [x] Update `src/index.js` file to use new Root component (see example below)
* [ ] Move any props from `src/apps/AppManager.jsx` into appropriate `FullApp` or `SlimApp` container and update imports
* [ ] Update any remaining imports and verify routing works and all tests pass
* [ ] Delete `src/Apps.jsx` and `src/apps/AppManager.jsx` files (will eliminate `React.createElement` which is deprecated in React 15.5 and will be removed in 16)
* [ ] Add `redux-promise-middleware` (to handle middleware), `redux-thunk` (to handle async actions), and `redux-logger` (to handle logging) libraries
* [ ] Implement `srcs/store/configureStore.js` (see example below - uses [Redux DevTools](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwiGkPT2kPbXAhWCc98KHfGrBVoQFggnMAA&url=https%3A%2F%2Fchrome.google.com%2Fwebstore%2Fdetail%2Fredux-devtools%2Flmhkpmbekcpmknklioeibfkpmmfibljd%3Fhl%3Den&usg=AOvVaw0nx2UHMZL6wwwf2BNRTg5T))
* [ ] Create `src/reducers/index.js` to set up root reducer (see example below)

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

Example `src/reducers/index.js`:
```js
import { combineReducers } from 'redux';
import { routerReducer } from 'react-router-redux';

const rootReducer = combineReducers({
  routing: routerReducer
  // additional reducers added here
});

export default rootReducer;
```

### 4. Refactor `FullApp` and `SlimApp` as Redux containers

For each container:
* Step 1 - Define `mapStateToProps`, and `mapDispatchToProps` and hook up to new redux store using `connect`
* Step 2 - Move any corresponding stylesheets into `/styles` folder and update imports
* Step 3 - Move any corresponding utils in `/utils` folder and update imports\
* Step 4 - Move any pieces of state that aren't component-specific to the redux store and pass in
* Step 5 - Move any functions that aren't component-specific to the `/utils` folder and import
* Step 6 - Refactor any data flow logic to be an action and pass in

### 5. Refactor remaining components by feature

Recommend refactoring features in groups of related components:
* Group 1: `LandingPage`
* Group 2: `NavBar`, `FormList`, `ShortcutViewer`, `LandingPageForm`
* Group 3: `DashboardViewManager`
* Group 4: `PatientControlPanel`, `SummaryHeader`
* Group 5: `PreEncounterView`, `PostEncounterView`, `EncounterView`
* Group 6: `NotesPanel`
* Group 7: `FluxNotesEditor`, `ContextPortal`, `ContextItem`, `EditorToolbar`, `StructuredFieldPlugin`
* Group 8: `NoteAssistant`, `ContextTray`, `TemplateForm`, `ContextOptions`
* Group 9: `TargetedDataPanel`
* Group 10: `TargetedDataSubpanel`
* Group 11: `TabularNameValuePairsVisualizer`, `NarrativeNameValuePairsVisualizer`
* Group 12: `TimelineEventsVisualizer`, `TimelineLegend`, `HoverItem`, `Item`
* Group 13: `TargetedDataControl`, `ConditionSelection`, `ClinicalEventSelection`
* Group 14: `Minimap`, `SlateSuggestionsDist` (lib)

For each group, perform the following steps to refactor to use Redux:
* Step 1 - Move component into `/components` folder and update imports
* Step 2 - Move any corresponding stylesheets into `/styles` folder and update imports
* Step 3 - Move any corresponding utils in `/utils` folder and update imports
* Step 4 - Move any pieces of state that aren't component-specific to the redux store and pass in
* Step 5 - Move any functions that aren't component-specific to the `/utils` folder and import
* Step 6 - Refactor any data flow logic to be an action and pass in

Recommend evaluating use of the following components which don't appear in the redux architecture:
* `ClinicalTrialForm` (used in `Shortcuts.json`)
* `DataCaptureForm` (not used)
* `DeceasedForm` (used in `Shortcuts.json`)
* `FormSearch` (not used)
* `ProgressionForm` (used in `Shortcuts.json`)
* `StagingForm` (used in `Shortcuts.json`)
* `ToxicityForm` (used in `Shortcuts.json`)
* `DatePicker` (used in `ClinicalTrialForm`, `DeceasedForm`, and `ProgressionForm` in this list)
