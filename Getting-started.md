## 1. Setup
Install from npm:
`npm install d3-charts-dto`.

## 2. Create Charts 

The library is deigned that all components of a chart are modular and can be plugged in like lego blocks. 

For example, you can start by adding only a chart graph, then you can add X and Y axis to it, add legend + tooltip to it, and add interaction to it so the tooltip gets updated when you interact with the chart, and you can add regions indicating there are missing data for the chart. 

### Create a new bare chart by calling 
```
import LineChart from 'd3-charts-dto/lib/javascripts/Charts/LineChart.js';

let singleLineChart = new LineChart({
    height: 200,
    element: d3.select('#chart0'),
    type: 'line',
    data: [[{x: 2015-01-01, y: 40}, {x: 2015-02-01, y: 50}, {x: 2015-03-01, y: 60} ... ],
           [{x: 2015-01-01, y: 20}, {x: 2015-02-01, y: 30}, {x: 2015-03-01, y: 20} ... ]]
});

singleLineChart.init();
```

Then you will see the chart:

![chart](https://i.imgsafe.org/75c1e916cb.png)

Chart types available at this stage:
* Line chart (include multiple series line chart)
* Bar chart (include stack bar chart)
* Pie Chart 


### Adding X and Y Axis

```
import XAxis from 'd3-charts-dto/lib/javascripts/Charts/XAxis';
import YAxis from 'd3-charts-dto/lib/javascripts/Charts/YAxis';

let xAxis = new XAxis({chart: lSingle});
let yAxis = new YAxis({chart: lSingle});

```

Then you will get:

![](https://i.imgsafe.org/75fe0e6327.png)



