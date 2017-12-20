## Features
This prototype is designed to demonstrate the concept of a clinician entering or dictating a clinical note that includes structured data embedded within it. A patient summary is shown for reference during the authoring of new clinical notes and provide incentive to identifying structured data during note authoring and review. The clinican can leverage templates for note creation. When authoring a note and within a structured field, Flux Notes displays a simple "point-of-sale" inspired "form" for choosing values that are part of the current structured field.

In addition, a no-patient version of the above concept has been created for situations where EHR integration is not possible and to facilitate use at hospitals without requiring installation. In no-patient mode, the clinican choosing the type of data being authored and then uses the point-of-sale form from above to author the content which produces the equivalent structured field text that can be pasted into their EHR's note entry area as part of authoring a clinical note.

## Getting Started

* Git clone the repository
* Check out the master branch (or the branch you want to work in)
* In a terminal navigate into the flux folder (stay at the project root)
* Enter 'yarn install'
* Enter 'yarn start' to launch the development web server and open a browser to view the application
* To view patient mode, append patient to the end of the default url (result url would be http://localhost:3000/#/patient)

## Technologies Used:

* [React.js](https://facebook.github.io/react/), our library of choice for building our UI
* [Redux](https://redux.js.org/), our library for managing our predictable state container for React.
* [Material UI](http://www.material-ui.com/#/), for pre-made UI components
* [React-FlexBox-Grid](https://roylee0704.github.io/react-flexbox-grid/), for flex-box driven bootstrap-style grids
* [Slate.js](https://github.com/ianstormtaylor/slate), version 0.20.2 and below, our library of choice for an interactive editor
* [React-Router v4](https://reacttraining.com/react-router/web/guides/philosophy), for browser routing
* [react-day-picker](https://github.com/gpbl/react-day-picker), for selecting dates
* [run-script-os](https://www.npmjs.com/package/run-script-os), for os-specific testing
* [chai](http://chaijs.com/api/), for human-readable expectations
* [testcafe](https://devexpress.github.io/testcafe/documentation/test-api/), for ui-driven testing 
* [enzyme (currently 2.x)](https://github.com/airbnb/enzyme/tree/master/docs/api) & required subsidiary libraries, for react-behavior driven testing:
  * enzyme-adapter-react-15
  * react-test-renderer
* [shr_rest_client](https://www.npmjs.com/package/shr_rest_client) module is used. This module is the generated javascript client implementation of our Swagger API that is used to make REST API calls.
