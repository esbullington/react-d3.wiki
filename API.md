> [Wiki](Home) ▸ **API Reference**

At the moment, react-d3 only officially supports Node/NPM/browserify, although a minified browser build is also available under `dist/public/js`.  Everything in the web build is scoped to the `rd3` global variable name.

Using browserify, you can import `react-d3` to a variable name of your choosing.  Throughout the documentation, the top-level variable name `rd3` is used:

`var rd3 = require('react-d3');`

react-d3 uses [semantic versioning](http://semver.org). The current version of react-d3 is available under `rd3.version`.

The following charts are available:

* [BarChart](BarChart)
* [LineChart](LineChart)
* PieChart
* AreaChart
* Treemap
* ScatterChart