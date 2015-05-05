> [Wiki](Home) ▸ **API**

At the moment, react-d3 only officially supports Node/NPM/browserify, although a minified browser build is also available under `dist/public/js`.  Everything in the web build is scoped to the `rd3` global variable name.

Using Browserify, you can import `react-d3` to a variable name of your choosing.  Throughout the documentation, the top-level variable name `rd3` is used:

`var rd3 = require('react-d3');`

react-d3 uses [semantic versioning](http://semver.org). Using the above example of `rd3` as library name, the current version of react-d3 would available under `rd3.version`.

### Chart Types
(All charts implement the common base [Chart](Chart), which can be of form [BasicChart](BasicChart) or [LegendChart](LegendChart).)
* **Cartesian Charts** (charts which implement the [CartesianChartPropsMixin](CartesianChartPropsMixin))
  * [AreaChart](AreaChart)
  * [BarChart](BarChart)
  * [LineChart](LineChart)
  * [ScatterChart](ScatterChart)
* [CandlestickChart](CandlestickChart)
* [PieChart](PieChart)
* [Treemap](Treemap)