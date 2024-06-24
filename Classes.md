# Classes
There are some classes that are usedin the project. Every class has a specific graph design. The classes are:

## GrahpVerticalBar

This class is used to create a vertical bar graph. It has the following attributes:

### Attributes
| Attribute | Description | Type |
| --- | --- | --- |
| canvasOffSet| The offset of the canvas | Number |
| backgroundColor | The background color of the canvas expresed in HEX| String |
| axisColor | The color of the axis expressed in HEX | String |
| axisBorder | The border of the axis | Number |
| axisOffSet | The offset of the axis | Number |
| dataOffSet | The space between data groups | Number |
| border | The border of the bars | Number |
| showBorder | If the bars have border | Boolean |
| strokeBarColor | The color of the border of the bars | String |
| backgroundBarColor | The color of the bars | String |
| span | The space between the bars | Number |
| xTags | If the x axis has tags | Boolean |
| yTags | If the y axis has tags | Boolean |
| offSetText | The offset of the text | Number |
| textFamily | The font family of the text | String |
| textSize | The size of the text | Number |
| foregroundColor | The color of the text | String |
| textAngle | The angle of the text | Number |

### Methods
| Method | Description | Parameters | Return |
| --- | --- | --- | --- |
|GrahpVerticalBar("canvasId") | Constructor of the class | canvasId: The id of the canvas |   |
| DrawGraph(data) | Draws the graph | data: The data to be drawn | void |

### Data Type
The data is an array of arrays. Each array represents a group of bars. Each group of bars is an array of objects. Each object represents a bar. The object has the following attributes:

| Attribute | Description | Type |
| --- | --- | --- |
| name | The name of the bar | String |
| value | The value of the bar | Number |
| color | The color of the bar expressed in HEX | String |

```javascript	
const DATA = [
    [{name: "A", value: 10 , color: "#FFFFFF"}, {name: "B", value: 20, color: "#000000"}],
    [{name: "C", value: 30, color: "#FFFFFF"}, {name: "D", value: 40, color: "#000000"}]
]
```

### Example
```javascript
const DATA = [
    [{name: "A", value: 10 , color: "#FFFFFF"}, {name: "B", value: 20, color: "#000000"}],
    [{name: "C", value: 30, color: "#FFFFFF"}, {name: "D", value: 40, color: "#000000"}]
]

const graph = new GrahpVerticalBar("canvasId");

graph.DrawGraph(DATA);
```

