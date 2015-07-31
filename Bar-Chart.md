> [Wiki](Home) ▸ [API](API) ▸ [Chart Types](Chart Types) ▸ **BarChart**

![rd3 Bar Chart](http://i.imgur.com/GcGXlIj.png?1)

Starting from v0.3.2, we made Bar Chart into a multi-series chart (a stacked chart). So you can pass in props that is supported by [Cartesian Chart](https://github.com/esbullington/react-d3/wiki/CartesianChartPropsMixin) as well. So it supports prop like legend(bool).

*However if you want to achieve single-series chart for now, you can pass in a single series data. We're very sorry the inconvenience but a more high level API will be supported in the future to let you disable stacked chart.*

### Available Properties

* [**Cartesian Chart Props Mixin**](https://github.com/esbullington/react-d3/wiki/CartesianChartPropsMixin)

* **rangeRoundBandsPadding** - Padding between Bars
  * Type: `React.PropTypes.number`
  * Default: `zero`

* **stackOffset** - Props for [d3.layout.stacked](// https://github.com/mbostock/d3/wiki/Stack-Layout#offset)
  * Type: `React.PropTypes.oneOf(['silhouette', 'expand', 'wigget', 'zero'])`
  * Default: `zero`

