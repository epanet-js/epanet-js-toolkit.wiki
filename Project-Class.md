## Project Class

Create a `Project` object by instancing the `epanetJs.Project` class with a `Workspace` object.

```javascript
import { Workspace, Project } from `epanet-js`
const ws = new Workspace()
const model = new Project(ws)
```


### Class Methods


|Functions|Description|
|-------------|---------|
|[Project Functions](#project-functions) | These functions are used to manage a project|
|[Hydraulic Analysis Functions](#hydraulic-analysis-functions) | These functions are used to perform a hydraulic analysis|
|[Water Quality Analysis Functions](#water-quality-analysis-functions) | These functions are used to perform a water quality analysis|
|[Reporting Functions](#Reporting-Functions) | These functions are used to report simulation results|
|[Analysis Options Functions](#Analysis-Options-Functions) | These functions are used to get and set analysis options|
|[Network Node Functions](#Network-Node-Functions) | These functions are used for working with network nodes|
|[Nodal Demand Functions](#Nodal-Demand-Functions) | These functions are used for managing nodal demands|
|[Network Link Functions](#Network-Link-Functions) | These functions are used for working with network links|
|[Time Pattern Functions](#Time-Pattern-Functions) | These functions are used for working with time patterns|
|[Data Curve Functions](#Data-Curve-Functions) | These functions are used for working with data curves|
|[Simple Control Functions](#Simple-Control-Functions) | These functions are used for working with simple conditional controls|
|[Rule-Based Control Functions](#Rule-Based-Control-Functions) | These functions are used for working with rule-based controls|

## Project Functions
These functions are used to manage a project [More...](Project-Functions)

| Function | Description |
| --- | --- |
| <a href="Project-Functions#open"><code>open</code></a> | Opens an EPANET input file & reads in network data. |
| <a href="Project-Functions#close"><code>close</code></a> | Closes a project and frees all of its memory. |
| <a href="Project-Functions#runProject"><code>runProject</code></a> | Runs a complete EPANET simulation. |
| <a href="Project-Functions#init"><code>init</code></a> | Initializes an EPANET project. |
| <a href="Project-Functions#getCount"><code>getCount</code></a> | Retrieves the number of objects of a given type in a project. |
| <a href="Project-Functions#getTitle"><code>getTitle</code></a> | Retrieves the title lines of the project. |
| <a href="Project-Functions#setTitle"><code>setTitle</code></a> | Sets the title lines of the project. |
| <a href="Project-Functions#saveInpFile"><code>saveInpFile</code></a> | Saves a project's data to an EPANET-formatted text file. |

## Hydraulic Analysis Functions
These functions are used to perform a hydraulic analysis.

| Function | Description |
| --- | --- |
| <a href="Hydraulic-Analysis-Functions#solveH"><code>solveH</code></a> | Runs a complete hydraulic simulation with results for all time periods written to a temporary hydraulics file. |
| <a href="Hydraulic-Analysis-Functions#useHydFile"><code>useHydFile</code></a> | Uses a previously saved binary hydraulics file to supply a project's hydraulics. |
| <a href="Hydraulic-Analysis-Functions#openH"><code>openH</code></a> | Opens a project's hydraulic solver. |
| <a href="Hydraulic-Analysis-Functions#initH"><code>initH</code></a> | Initializes a network prior to running a hydraulic analysis. |
| <a href="Hydraulic-Analysis-Functions#runH"><code>runH</code></a> | Computes a hydraulic solution for the current point in time. |
| <a href="Hydraulic-Analysis-Functions#nextH"><code>nextH</code></a> | Determines the length of time until the next hydraulic event occurs in an extended period simulation. |
| <a href="Hydraulic-Analysis-Functions#saveH"><code>saveH</code></a> | Transfers a project's hydraulics results from its temporary hydraulics file to its binary output file, where results are only reported at uniform reporting intervals. |
| <a href="Hydraulic-Analysis-Functions#saveHydFile"><code>saveHydFile</code></a> | Saves a project's temporary hydraulics file to disk. |
| <a href="Hydraulic-Analysis-Functions#closeH"><code>closeH</code></a> | Closes the hydraulic solver freeing all of its allocated memory. |


## Water Quality Analysis Functions
These functions are used to perform a water quality analysis.

| Function | Description |
| --- | --- |
| <code>solveQ</code> | Runs a complete water quality simulation with results at uniform reporting intervals written to the project's binary output file. |
| <code>openQ</code> | Opens a project's water quality solver. |
| <code>initQ</code> | Initializes a network prior to running a water quality analysis. |
| <code>runQ</code> | Makes hydraulic and water quality results at the start of the current time period available to a project's water quality solver. |
| <code>nextQ</code> | Advances a water quality simulation over the time until the next hydraulic event. |
| <code>stepQ</code> | Advances a water quality simulation by a single water quality time step. |
| <code>closeQ</code> | Closes the water quality solver, freeing all of its allocated memory. |

## Reporting Functions
These functions are used to report simulation results. 

| Function | Description |
| --- | --- |
| <code>writeLine</code> | Writes a line of text to a project's report file. |
| <code>report</code> | Writes simulation results in a tabular format to a project's report file. |
| <code>copyReport</code> | Copies the current contents of a project's report file to another file. |
| <code>clearReport</code> | Clears the contents of a project's report file. |
| <code>resetReport</code> | Resets a project's report options to their default values. |
| <code>setReport</code> | Processes a reporting format command. |
| <code>setStatusReport</code> | Sets the level of hydraulic status reporting. |
| <code>getStatistic</code> | Retrieves a particular simulation statistic. |
| <code>getResultIndex</code> | Retrieves the order in which a node or link appears in an output file. |

## Analysis Options Functions
These functions are used to get and set analysis options.

| Function | Description |
| --- | --- |
| <code>getFlowUnits</code> | Retrieves a project's flow units. |
| <code>getOption</code> | Retrieves the value of an analysis option. |
| <code>getQualityInfo</code> | Gets information about the type of water quality analysis requested. |
| <code>getQualityType</code> | Retrieves the type of water quality analysis to be run. |
| <code>getTimeParameter</code> | Retrieves the value of a time parameter. |
| <code>setFlowUnits</code> | Sets a project's flow units. |
| <code>setOption</code> | Sets the value for an anlysis option. |
| <code>setQualityType</code> | Sets the type of water quality analysis to run. |
| <code>setTimeParameter</code> | Sets the value of a time parameter. |

## Network Node Functions
These functions are used for working with network nodes.

| Function | Description |
| --- | --- |
| <code>addNode</code> | Adds a new node to a project. |
| <code>deleteNode</code> | Deletes a node from a project. |
| <code>getNodeIndex</code> | Gets the index of a node given its ID name. |
| <code>getNodeId</code> | Gets the ID name of a node given its index. |
| <code>setNodeId</code> | Changes the ID name of a node. |
| <code>getNodeType</code> | Retrieves a node's type given its index. |
| <code>getNodeValue</code> | Retrieves a property value for a node. |
| <code>setNodeValue</code> | Sets a property value for a node. |
| <code>setJunctionData</code> | Sets a group of properties for a junction node. |
| <code>setTankData</code> | Sets a group of properties for a tank node. |
| <code>getCoordinates</code> | Gets the (x,y) coordinates of a node. |
| <code>setCoordinates</code> | Sets the (x,y) coordinates of a node. |

## Nodal Demand Functions
These functions are used for managing nodal demands.

| Function | Description |
| --- | --- |
| <code>addDemand</code> | appends a new demand to a junction node demands list. |
| <code>deleteDemand</code> | deletes a demand from a junction node. |
| <code>getBaseDemand</code> | Gets the base demand for one of a node's demand categories. |
| <code>getDemandIndex</code> | Retrieves the index of a node's named demand category. |
| <code>getDemandModel</code> | Retrieves the type of demand model in use and its parameters. |
| <code>getDemandName</code> | Retrieves the name of a node's demand category. |
| <code>getDemandPattern</code> | Retrieves the index of a time pattern assigned to one of a node's demand categories. |
| <code>getNumberOfDemands</code> | Retrieves the number of demand categories for a junction node. |
| <code>setBaseDemand</code> | Sets the base demand for one of a node's demand categories. |
| <code>setDemandModel</code> | Sets the type of demand model to use and its parameters. |
| <code>setDemandName</code> | Assigns a name to a node's demand category. |
| <code>setDemandPattern</code> | Sets the index of a time pattern used for one of a node's demand categories. |

## Network Link Functions
These functions are used for working with network links. 

| Function | Description |
| --- | --- |
| <code>addLink</code> | Adds a new link to a project. |
| <code>deleteLink</code> | Deletes a link from the project. |
| <code>getLinkIndex</code> | Gets the index of a link given its ID name. |
| <code>getLinkId</code> | Gets the ID name of a link given its index. |
| <code>setLinkId</code> | Changes the ID name of a link. |
| <code>getLinkType</code> | Retrieves a link's type. |
| <code>setLinkType</code> | Changes a link's type. |
| <code>getLinkNodes</code> | Gets the indexes of a link's start- and end-nodes. |
| <code>setLinkNodes</code> | Sets the indexes of a link's start- and end-nodes. |
| <code>getLinkValue</code> | Retrieves a property value for a link. |
| <code>setLinkValue</code> | Sets a property value for a link. |
| <code>setPipeData</code> | Sets a group of properties for a pipe link. |
| <code>getPumpType</code> | Retrieves the type of head curve used by a pump. |
| <code>getHeadCurveIndex</code> | Retrieves the curve assigned to a pump's head curve. |
| <code>setHeadCurveIndex</code> | Assigns a curve to a pump's head curve. |
| <code>getVertexCount</code> | Retrieves the number of internal vertex points assigned to a link. |
| <code>getVertex</code> | Retrieves the coordinate's of a vertex point assigned to a link. |
| <code>setVertices</code> | Assigns a set of internal vertex points to a link. |

## Time Pattern Functions
These functions are used for working with time patterns. 

| Function | Description |
| --- | --- |
| <code>addPattern</code> | Adds a new time pattern to a project. |
| <code>deletePattern</code> | Deletes a time pattern from a project. |
| <code>getPatternIndex</code> | Retrieves the index of a time pattern given its ID name. |
| <code>getPatternId</code> | Retrieves the ID name of a time pattern given its index. |
| <code>setPatternId</code> | Changes the ID name of a time pattern given its index. |
| <code>getPatternLenth</code> | Retrieves the number of time periods in a time pattern. |
| <code>getPatternValue</code> | Retrieves a time pattern's factor for a given time period. |
| <code>setPatternValue</code> | Sets a time pattern's factor for a given time period. |
| <code>getAveragePatternValue</code> | Retrieves the average of all pattern factors in a time pattern. |
| <code>setPattern</code> | Sets the pattern factors for a given time pattern. |


## Data Curve Functions
These functions are used for working with data curves.

| Function | Description |
| --- | --- |
| <code>addCurve</code> | Adds a new data curve to a project. |
| <code>deleteCurve</code> | Deletes a data curve from a project. |
| <code>getCurveIndex</code> | Retrieves the index of a curve given its ID name. |
| <code>getCurveId</code> | Retrieves the ID name of a curve given its index. |
| <code>setCurveId</code> | Changes the ID name of a data curve given its index. |
| <code>getCurveLenth</code> | Retrieves the number of points in a curve. |
| <code>getCurveType</code> | Retrieves a curve's type. |
| <code>getCurveValue</code> | Retrieves the value of a single data point for a curve. |
| <code>setCurveValue</code> | Sets the value of a single data point for a curve. |
| <code>setCurve</code> | assigns a set of data points to a curve. |

## Simple Control Functions
These functions are used for working with simple conditional controls.

| Function | Description |
| --- | --- |
| <code>addControl</code> | Adds a new simple control to a project. |
| <code>deleteControl</code> | Deletes an existing simple control. |
| <code>getControl</code> | Retrieves the properties of a simple control. |
| <code>setControl</code> | Sets the properties of an existing simple control. |

## Rule-Based Control Functions
These functions are used for working with rule-based controls.

| Function | Description |
| --- | --- |
| <code>addRule</code> | Adds a new rule-based control to a project. |
| <code>deleteRule</code> | Deletes an existing rule-based control. |
| <code>getRule</code> | Retrieves summary information about a rule-based control. |
| <code>getRuleId</code> | Gets the ID name of a rule-based control given its index. |
| <code>getPremise</code> | Gets the properties of a premise in a rule-based control. |
| <code>setPremise</code> | Sets the properties of a premise in a rule-based control. |
| <code>setPremiseIndex</code> | Sets the index of an object in a premise of a rule-based control. |
| <code>setPremiseStatus</code> | Sets the status being compared to in a premise of a rule-based control. |
| <code>setPremiseValue</code> | Sets the value in a premise of a rule-based control. |
| <code>getThenAction</code> | Gets the properties of a THEN action in a rule-based control. |
| <code>setThenAction</code> | Sets the properties of a THEN action in a rule-based control. |
| <code>getElseAction</code> | Gets the properties of an ELSE action in a rule-based control. |
| <code>setElseAction</code> | Sets the properties of an ELSE action in a rule-based control. |
| <code>setRulePriority</code> | Sets the priority of a rule-based control. |