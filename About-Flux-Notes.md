## Features
This prototype is designed to demonstrate the concept of a clinician entering or dictating a clinical note that includes structured data embedded within it. A patient summary is shown for reference during the authoring of new clinical notes and provide incentive to identifying structured data during note authoring and review. The clinician can leverage templates for note creation. When authoring a note and within a structured field, Flux Notes displays a simple "point-of-sale" inspired "form" for choosing values that are part of the current structured field.

In addition, a no-patient version of the above concept has been created for situations where EHR integration is not possible and to facilitate use at hospitals without requiring installation. In no-patient mode, the clinican choosing the type of data being authored and then uses the point-of-sale form from above to author the content which produces the equivalent structured field text that can be pasted into their EHR's note entry area as part of authoring a clinical note.

## Getting Started

* Git clone the repository
* Check out the master branch (or the branch you want to work in)
* In a terminal navigate into the flux folder (stay at the project root)
* Enter 'yarn install'
* If you get the following error doing 'yarn install':

``` 
error An unexpected error occurred: "https://registry.yarnpkg.com/babel-register/-/b
abel-register-6.26.0.tgz: unable to get local issuer certificate".
```


You need to update yarn configurations by entering the following commands:

``` yarn config set strict-ssl false ```

* Enter 'yarn start' to launch the development web server and open a browser to view the application
* To view patient mode, append patient to the end of the default url (result url would be http://localhost:3000/#/patient)

## Technologies Used:

* [React.js](https://facebook.github.io/react/), our library of choice for building our UI
* [Redux](https://redux.js.org/), our library for managing our predictable state container in React
* [Material UI](http://www.material-ui.com/#/), for pre-made UI components
* [React-FlexBox-Grid](https://roylee0704.github.io/react-flexbox-grid/), for flex-box driven bootstrap-style grids
* [Slate.js](https://github.com/ianstormtaylor/slate), version 0.20.2 and below, our library of choice for an interactive editor
* [React-Router v4](https://reacttraining.com/react-router/web/guides/philosophy), for browser routing
* [react-calendar-timeline](https://github.com/namespace-ee/react-calendar-timeline) v0.16.1, for Timeline visualizer
* [rc-calendar](https://www.npmjs.com/package/rc-calendar), for selecting dates in full mode
* [react-day-picker](https://github.com/gpbl/react-day-picker), for selecting dates in slim mode
* [run-script-os](https://www.npmjs.com/package/run-script-os), for os-specific testing
* [chai](http://chaijs.com/api/), for human-readable expectations
* [testcafe](https://devexpress.github.io/testcafe/documentation/test-api/), for ui-driven testing 
* [enzyme (currently 2.x)](https://github.com/airbnb/enzyme/tree/master/docs/api) & required subsidiary libraries, for react-behavior driven testing:
  * enzyme-adapter-react-15
  * react-test-renderer
* [shr_rest_client](https://www.npmjs.com/package/shr_rest_client) module is used. This module is the generated javascript client implementation of our Swagger API that is used to make REST API calls
* [d3-scale](https://github.com/d3/d3-scale) module is used for scaling quantitative values in one domain to values in another (e.g. blood pressure values --> y coordinates on a graph) 
* [d3-array](https://github.com/d3/d3-array), provides convenient API for common analytic operations on arrays, for use in: Statistics, searching through arrays, transformations on arrays, building histograms, and determining histogram thresholds
* [d3-time](https://github.com/d3/d3-time), implements a convenient API for calendar math on top of ECMAScript Date
* [recharts](http://recharts.org/#/en-US/api), a charting library built on React components
* [AutoSuggest](http://react-autosuggest.js.org), a library defining primitives to build simple, flexible, WAI-ARIA compliant React autocomplete components.
* [fhirclient](https://github.com/smart-on-fhir/client-js), a library that allows handling of user authorization and support API operations against FHIR.
* [Fuse.Js](http://fusejs.io/), lightweight fuzzy-search library with zero dependencies.
* [ElasticLunr](http://elasticlunr.com/), lightweight full-text search engine in Javascript for browser search and offline search.
* [Lunr](https://lunrjs.com/), lightweight full-text search that powers ElasticLunr. Used for searching the content of an open clinical note.
* [Nock](https://github.com/nock/nock), an HTTP server mocking library used to mock out endpoints in unit tests.
* [react-fontawesome](https://github.com/danawoodman/react-fontawesome#readme), a somewhat outdated react wrapper on components defined in [Font Awesome v4](https://fontawesome.com/v4.7.0/icons/)
* [fhir-mapper](https://github.com/standardhealth/fhir-mapper), a library to support mapping arbitrary FHIR to mCODE-compliant and profiled FHIR