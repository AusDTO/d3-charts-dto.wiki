The following options can be passed in to a chart:

| Options            | Type    | Use                                                                                                     |
|--------------------|---------|---------------------------------------------------------------------------------------------------------|
| height             | int     | define the height of the chart                                                                          |
| element            | object  | a d3 selector to append the chart to                                                                    |
| margin             | object  | margins for the chart                                                                                   |
| units              | string  | unit for the data in this chart                                                                         |
| prefix             | string  | prefix for the data in this chart                                                                       |
| suffix             | string  | suffix for the data in this chart                                                                       |
| data               | array   | data to visualise                                                                                       |
| type               | string  | the type of chart to create, by default is 'line'                                                       |
| displayRoundedData | boolean | whether to round float to int in legend                                                                 |
| padding            | object  | padding around the chart                                                                                |
| isHighContrastMode | boolean | is the chart in high contrast mode? if so, use latColor for barr fill, and altLineStyle for line style  |
