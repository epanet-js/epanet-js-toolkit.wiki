## Examples


* [Step through the hydraulic simulation](#step-through-the-hydraulic-simulation)
* [New model builder API](#new-model-builder-api)


### Step through the hydraulic simulation

Use the openH - initH - runH - nextH - closeH series of functions to step through the simulation one hydraulic time step at a time.


```js
const {Project, Workspace} = require('epanet-js')
const tslib = require('tslib')
var fs = require('fs');

const net1 = fs.readFileSync('net1.inp')

const ws = new Workspace();
const model = new Project(ws);

ws.writeFile('net1.inp', net1);

model.open('net1.inp', 'report.rpt', 'out.bin');

const n11Index = model.getNodeIndex('11')

model.openH();
model.initH(11);

let tStep = Infinity;
do {
  const cTime = model.runH();
  const pressure = model.getNodeValue(n11Index, 11)
  console.log(`Current Time: - ${cTime}, Node 11 Pressure: ${pressure.toFixed(2)}`)

  tStep = model.nextH();
} while (tStep > 0);

model.saveH();
model.closeH();
```



### New model builder API

Allows networks to be built completely from function calls instead of from an input file.




```js
import {Project, Workspace} from 'epanet-js'

const ws = new Workspace();
const model = new Project(ws);

model.init('report.rpt', 'out.bin', 0, 0);

const n1Index = model.addNode('N1', NodeType.Junction);
const n2Index = model.addNode('N2', NodeType.Junction);
model.setJunctionData(n1Index, 700, 0, '');
model.setJunctionData(n2Index, 400, 0, '');

const l1Index = model.addLink('L1',LinkType.Pipe,'N1','N2')
```

