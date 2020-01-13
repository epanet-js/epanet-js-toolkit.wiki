## Project Class - Project Functions


### runProject

 Runs a complete EPANET simulation.


```typescript
runProject(inputFile: String, reportFile: String, outputFile: String): void
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
| inputFile | <code>String </code> |  |
| reportFile | <code>String </code> |  |
| outputFile | <code>String </code> |  |


**Returns**

<code>void</code>




## 





### init

 Initializes an EPANET project.

```typescript
runProject(rptFile: String, outFile: String, unitType: FlowUnits, headLosstype: HeadLossType): void
```


**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  rptFile | <code>String</code> | 	the name of a report file to be created (or "" if not needed) |
|  outFile | <code>String</code> |  the name of a binary output file to be created (or "" if not needed).|
|  unitType | <code>FlowUnits</code> | the choice of flow units  |
|  headLosstype | <code>HeadLossType</code> | the choice of head loss formula |

This function should be called immediately after EN_createproject if an EPANET-formatted input file will not be used to supply network data. If the project receives it's network data from an input file then there is no need to call this function.


## 




#### open
Opens an EPANET input file & reads in network data. 


```typescript
open(inputFile: String, reportFile: String, outputFile: String): void
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
| inputFile | <code> String</code> |  |
| reportFile | <code>String </code> |  |
| outputFile | <code> String</code> |  |

**Returns**

<code>void</code>


## 
 
#### getCount
Retrieves the number of objects of a given type in a project.


```typescript
getCount(obj: CountType): number 
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
| obj | <code>CountType</code> |  |


**Returns**

<code>void</code>


## 
 
#### getTitle
 Retrieves the title lines of the project. 
 

```typescript
getTitle(): void
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |


**Returns**

<code>void</code>



## 


#### setTitle
 Sets the title lines of the project.
 


```typescript
setTitle( line1: String, line2: String, line3: String): void
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
| line1 | <code>String</code> |  |
| line2 | <code>String</code> |  |
| line3 | <code>String</code> |  |


**Returns**

<code>void</code>


## 


#### saveInpFile
 Saves a project's data to an EPANET-formatted text file. 
 

```typescript
saveInpFile( filename: String): void
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
| filename | <code>String </code> |  |


**Returns**

<code>void</code>



## 


#### close
 Closes a project and frees all of its memory. 



```typescript
close(): void
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |


**Returns**

<code>void</code>

