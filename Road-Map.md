- Element
  - Axis
  - Component (simple attributes)
    - Bar, Trend, Label, Wordcloud, Sector, Arc, SVG
  - Chart (includes dimension, series and tuples in the attributes)
    - Orthogonal (can have axes)
      - Barchart, Stackedbarchar, Trendchar, Scatterchart, Bubblechart
    - Non orthogonal (don't use axes)
    - Table, Spiderchart, Piechart, Stackedbar

W.r.t attributes:
- Element: {}
 - Component: {}
    - Rectangular: {}
      - Bar: {x, y, width, height, value, scale, towards, domain}
      - Trend: {x, y, width, height, values, scale, towards, domain}
      - Label: {x, y, width, height, text}
      - Wordcloud: {x, y, width, height, words, palette}
      - Sector: {cx, cy, r, value, scale, domain, initialAngle}
      - Arc: {cx, cy, r, value, scale, domain, initialAngle}
      - SVG: it depends ???


W.r.t methods:

- Element
  * .attr(): returns the attributes of the element
  * .attr(key, value): sets to `value` the attribute `key` of the element
  * .attr(object): extends the attributes of the element with `object`
  * .update(duration, delay): After `delay` with an animation of `duration` ms, updates the representation of the element with its current attributes

- Component
- Chart
  - Orthogonal:
    * .addDimensionAxis(side): adds to the chart an axis to mark each member of `dimension` in the `side`. Returns that axis
    * .addDomainAxis(side): adds to the chart an axis to mark the domain of the chart in the `side`. Returns that axis

> side: 'top', 'bottom', 'left', 'right'

Axis
- Attributes:
 - textFormat: function that processes the tick string (the tick number)
 - tickInterval: distance in the domain between each pair of ticks