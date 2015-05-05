> [Wiki](Home) ▸ **API**

At the moment, react-d3 only officially supports Node/NPM/browserify, although a minified browser build is also available under `dist/public/js`.  Everything in the web build is scoped to the `rd3` global variable name.

Using Browserify, you can import `react-d3` to a variable name of your choosing.  Throughout the documentation, the top-level variable name `rd3` is used:

```javascript
var rd3 = require('react-d3');
```

react-d3 uses [semantic versioning](http://semver.org). Using the above example of `rd3` as library name, the current version of react-d3 would available under `rd3.version`.

### Charts

There are various charts available, including Cartesian and non-Cartesian charts. Please check [Chart Types](Chart-Types) for the full list.

### Mixins

Currently there is only a single mixin, the [CartesianChartPropsMixin](CartesianChartPropsMixin), which provides common features for all Cartesian-style charts.