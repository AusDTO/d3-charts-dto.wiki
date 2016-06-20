## 1. Setup
Install from npm:
`npm install d3-charts-dto`.

## 2. Create Charts 
Create a new chart by calling 
```
import LineChart from 'd3-charts-dto/lib/javascripts/Charts/LineChart.js';

let singleLineChart = new LineChart({
    height: 200,
    element: d3.select('#chart0'),
    type: 'line',
    data: [[{x: 2012-10-03, y: 40}, {x: 2012-10-04, y: 50}, {x: 2012-10-05, y: 60} ... ],
           [{x: 2012-10-03, y: 20}, {x: 2012-10-04, y: 30}, {x: 2012-10-05, y: 20} ... ]]
});
```

Then you will see the chart:

![chart](https://i.imgsafe.org/75c1e916cb.png)

Chart types available at this stage:
* Line chart (include multiple series line chart)
* Bar chart (include stack bar chart)
* Pie Chart 





