## Generic options
The following options can be passed in to a chart:

| Options            | Type    | Use                                                                                                     |
|--------------------|---------|---------------------------------------------------------------------------------------------------------|
| height             | _int_    | define the height of the chart, default is 300                                                                          |
| element            | _object_  | a d3 selector to append the chart to                                                                    |
| margin             | _object_  | margins for the chart, default value: `{top: 40, right: 40, bottom: 40, left: 40}`                                                                                |
| units              | _string_  | unit for the data in this chart, default value: ''.                                                                       |
| prefix             | _string_  | prefix for the data in this chart, default value: ''.                                                                      |
| suffix             | _string_  | suffix for the data in this chart, default value: ''.                                                                       |
| data               | _array_   | data to visualise                                                                                       |
| type               | _string_  | the type of chart to create, by default is 'line'                                                    |
| displayRoundedData | _boolean_ | whether to round float to int in legend, by default is `false`                                                           |
| padding            | _object_  | padding around the chart, default is `{top: 0, right: 0, bottom: 0, left: 0}`                                                                            |
| isHighContrastMode | _boolean_ | is the chart in high contrast mode? if so, use latColor for barr fill, and altLineStyle for line style  |

## Stack bar options 
You can configure the stacking behaviour in the stack bar chart by passing in: 
`stacking = 'normal' | 'percentage'`;

if 'percentage', then the lowest y value for the chart will be 0, otherwise it will be whatever the smallest value of the entire data (include negative value). 

