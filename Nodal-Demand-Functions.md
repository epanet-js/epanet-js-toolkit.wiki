
## Nodal Demand Functions
These functions are used for managing nodal demands. [More...](Nodal-Demand-Functions)

| Function | Description |
| --- | --- |
| <a href="Nodal-Demand-Functions#addDemand"><code>addDemand</code></a> | appends a new demand to a junction node demands list. |
| <a href="Nodal-Demand-Functions#deleteDemand"><code>deleteDemand</code></a> | deletes a demand from a junction node. |
| <a href="Nodal-Demand-Functions#getBaseDemand"><code>getBaseDemand</code></a> | Gets the base demand for one of a node's demand categories. |
| <a href="Nodal-Demand-Functions#getDemandIndex"><code>getDemandIndex</code></a> | Retrieves the index of a node's named demand category. |
| <a href="Nodal-Demand-Functions#getDemandModel"><code>getDemandModel</code></a> | Retrieves the type of demand model in use and its parameters. |
| <a href="Nodal-Demand-Functions#getDemandName"><code>getDemandName</code></a> | Retrieves the name of a node's demand category. |
| <a href="Nodal-Demand-Functions#getDemandPattern"><code>getDemandPattern</code></a> | Retrieves the index of a time pattern assigned to one of a node's demand categories. |
| <a href="Nodal-Demand-Functions#getNumberOfDemands"><code>getNumberOfDemands</code></a> | Retrieves the number of demand categories for a junction node. |
| <a href="Nodal-Demand-Functions#setBaseDemand"><code>setBaseDemand</code></a> | Sets the base demand for one of a node's demand categories. |
| <a href="Nodal-Demand-Functions#setDemandModel"><code>setDemandModel</code></a> | Sets the type of demand model to use and its parameters. |
| <a href="Nodal-Demand-Functions#setDemandName"><code>setDemandName</code></a> | Assigns a name to a node's demand category. |
| <a href="Nodal-Demand-Functions#setDemandPattern"><code>setDemandPattern</code></a> | Sets the index of a time pattern used for one of a node's demand categories. |



#### addDemand
!!Intro!!

```typescript
addDemand(nodeIndex: number, baseDemand: number, demandPattern: string, demandName: string): void;
```
**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |

!!Outro!!

##

#### deleteDemand
!!Intro!!

```typescript
deleteDemand(nodeIndex: number, demandIndex: number): void;
```
**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |

!!Outro!!

##

#### getBaseDemand
!!Intro!!

```typescript
getBaseDemand(nodeIndex: number, demandIndex: number): number;
```
**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |

**Returns**

<code>Number</code>
!!Explain Return!!

!!Outro!!
##

#### getDemandIndex
!!Intro!!

```typescript
getDemandIndex(nodeIndex: number, demandName: string): number;
```
**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |

**Returns**

<code>Number</code>
!!Explain Return!!

!!Outro!!

##

#### getDemandModel
!!Intro!!

```typescript
getDemandModel(): {
type: DemandModel;
pmin: number;
preq: number;
pexp: number;
};
```
**Returns**

<code>Object</code>

```typescript
{
}

```


|  Property | Type | Description |
|  --- | --- | --- |
|  | <code></code> | |

!!Outro!!

##

#### getDemandName
!!Intro!!

```typescript
getDemandName(nodeIndex: number, demandIndex: number): string;
```
**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |

**Returns**

<code>Number</code>
!!Explain Return!!

!!Outro!!
##

#### getDemandPattern
!!Intro!!

```typescript
getDemandPattern(nodeIndex: number, demandIndex: number): number;
```
**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |

**Returns**

<code>Number</code>
!!Explain Return!!

!!Outro!!

##

#### getNumberOfDemands
!!Intro!!

```typescript
getNumberOfDemands(nodeIndex: number): number;
```
**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |

**Returns**

<code>Number</code>
!!Explain Return!!

!!Outro!!

##

#### setBaseDemand
!!Intro!!

```typescript
setBaseDemand(nodeIndex: number, demandIndex: number, baseDemand: number): void;
```
**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |

!!Outro!!

##

#### setDemandModel
!!Intro!!

```typescript
setDemandModel(type: DemandModel, pmin: number, preq: number, pexp: number): void;
```
**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |

!!Outro!!

##

#### setDemandName
!!Intro!!

```typescript
setDemandName(nodeIndex: number, demandIdx: number, demandName: string): void;
```
**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |

!!Outro!!

##

#### setDemandPattern
!!Intro!!

```typescript
setDemandPattern(nodeIndex: number, demandIndex: number, patIndex: number): void;
```
**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |

!!Outro!!