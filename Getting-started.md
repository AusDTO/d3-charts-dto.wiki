## 1. Setup
Install from npm:
`npm install d3-charts-dto`.

## 2. Create Charts 

The library is deigned that all components of a chart are modular and can be plugged in like lego blocks. 

For example, you can start by adding only a chart graph, then you can add X and Y axis to it, add legend + tooltip to it, and add interaction to it so the tooltip gets updated when you interact with the chart, and you can add regions indicating there are missing data for the chart. 

### Create a new bare chart by calling 
```
import LineChart from 'd3-charts-dto/lib/javascripts/Charts/LineChart.js';

let lineChart = new LineChart({
    height: 200,
    element: d3.select('#chart0'),
    type: 'line',
    data: [[{x: 2015-01-01, y: 40}, {x: 2015-02-01, y: 50}, {x: 2015-03-01, y: 60} ... ],
           [{x: 2015-01-01, y: 20}, {x: 2015-02-01, y: 30}, {x: 2015-03-01, y: 20} ... ]]
});

lineChart.init();
```

Then you will see the chart:

![chart](https://i.imgsafe.org/75c1e916cb.png)

Chart types available at this stage:
* Line chart (include multiple series line chart)
![line chart](https://i.imgsafe.org/764a7e2a24.png)
* Bar chart (include stack bar chart)
![bar chart](https://i.imgsafe.org/764a34fff9.png)
* Pie Chart 
![pie chart](https://i.imgsafe.org/764a82e056.png)


### Adding X and Y Axis

```
import XAxis from 'd3-charts-dto/lib/javascripts/Charts/XAxis';
import YAxis from 'd3-charts-dto/lib/javascripts/Charts/YAxis';

let xAxis = new XAxis({chart: lineChart});
let yAxis = new YAxis({chart: lineChart});

```

Then you will get:

![](https://i.imgsafe.org/75fe0e6327.png)



### Adding interactions and handle missing data

```
import Legend from 'd3-charts-dto/lib/javascripts/Charts/Legend.js';
import NullDataLayer from 'd3-charts-dto/lib/javascripts/Charts/NullDataLayer.js';
import OverlayLayer from 'd3-charts-dto/lib/javascripts/Charts/OverlayLayer.js';
import XAxis from 'd3-charts-dto/lib/javascripts/Charts/XAxis';
import YAxis from 'd3-charts-dto/lib/javascripts/Charts/YAxis';
import LineChart from 'd3-charts-dto/lib/javascripts/Charts/LineChart.js';

let lineChart = new LineChart({
    height: 200,
    element: d3.select('#chart0'),
    type: 'line',
    data: [[{x: 2015-01-01, y: 40}, {x: 2015-02-01, y: null}, {x: 2015-03-01, y: null} ... ],
           [{x: 2015-01-01, y: 20}, {x: 2015-02-01, y: 30}, {x: 2015-03-01, y: 20} ... ]]
});

lineChart.init();
let lineChartLegend = new Legend({chart: lineChart});
let lineChartOverlay = new OverlayLayer({chart: lineChart, legend: lineChartLegend, above: true});
let lineChartNullData = new NullDataLayer({chart: lineChart, legend: lineChartLegend, above: false});
```
Then you get:
![chart with interaction](https://i.imgsafe.org/761e004558.png)
