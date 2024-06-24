
For install the package, only clone the repository on your local machine

```bash	
git clone https://github.com/adesduende/GraphJS
```

In your project, import the library

```javascript
import { GrahpVerticalBar } from "./GraphJS/Classes.js";
```

and use it

```javascript
const DATA = [
    [{name: "A", value: 10 , color: "#FFFFFF"}, {name: "B", value: 20, color: "#000000"}],
    [{name: "C", value: 30, color: "#FFFFFF"}, {name: "D", value: 40, color: "#000000"}]
]

const graph = new GrahpVerticalBar("canvasId");
graph.DrawGraph(DATA);
```

