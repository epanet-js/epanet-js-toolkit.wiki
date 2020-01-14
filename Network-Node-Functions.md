
## Project Class - Network Node Functions
These functions are used for working with network nodes. [More...](Network-Node-Functions)

| Function | Description |
| --- | --- |
| <a href="Network-Node-Functions#addNode"><code>addNode</code></a> | Adds a new node to a project. |
| <a href="Network-Node-Functions#deleteNode"><code>deleteNode</code></a> | Deletes a node from a project. |
| <a href="Network-Node-Functions#getNodeIndex"><code>getNodeIndex</code></a> | Gets the index of a node given its ID name. |
| <a href="Network-Node-Functions#getNodeId"><code>getNodeId</code></a> | Gets the ID name of a node given its index. |
| <a href="Network-Node-Functions#setNodeId"><code>setNodeId</code></a> | Changes the ID name of a node. |
| <a href="Network-Node-Functions#getNodeType"><code>getNodeType</code></a> | Retrieves a node's type given its index. |
| <a href="Network-Node-Functions#getNodeValue"><code>getNodeValue</code></a> | Retrieves a property value for a node. |
| <a href="Network-Node-Functions#setNodeValue"><code>setNodeValue</code></a> | Sets a property value for a node. |
| <a href="Network-Node-Functions#setJunctionData"><code>setJunctionData</code></a> | Sets a group of properties for a junction node. |
| <a href="Network-Node-Functions#setTankData"><code>setTankData</code></a> | Sets a group of properties for a tank node. |
| <a href="Network-Node-Functions#getCoordinates"><code>getCoordinates</code></a> | Gets the (x,y) coordinates of a node. |
| <a href="Network-Node-Functions#setCoordinates"><code>setCoordinates</code></a> | Sets the (x,y) coordinates of a node. |


#### addNode
!!Intro!!

```typescript
addNode(id: string, nodeType: NodeType): number;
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

#### deleteNode
!!Intro!!

```typescript
deleteNode(index: number, actionCode: ActionCodeType): void;
```
**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |

!!Outro!!

##

#### getNodeIndex
!!Intro!!

```typescript
getNodeIndex(id: string): number;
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

#### getNodeId
!!Intro!!

```typescript
getNodeId(index: number): string;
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

#### setNodeId
!!Intro!!

```typescript
setNodeId(index: number, newid: string): void;
```
**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |

!!Outro!!

##

#### getNodeType
!!Intro!!

```typescript
getNodeType(index: number): NodeType;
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

#### getNodeValue
!!Intro!!

```typescript
getNodeValue(index: number, property: NodeProperty): number;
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

#### setNodeValue
!!Intro!!

```typescript
setNodeValue(index: number, property: NodeProperty, value: number): void;
```
**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |

!!Outro!!

##

#### setJunctionData
!!Intro!!

```typescript
setJunctionData(index: number, elev: number, dmnd: number, dmndpat: string): void;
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

#### setTankData
!!Intro!!

```typescript
setTankData(index: number, elev: number, initlvl: number, minlvl: number, maxlvl: number, diam: number, minvol: number, volcurve: string): void;
```
**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |

!!Outro!!

##

#### getCoordinates
!!Intro!!

```typescript
getCoordinates(index: number): {
x: number;
y: number;
};
```
**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |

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

#### setCoordinates
!!Intro!!

```typescript
setCoordinates(index: number, x: number, y: number): void;
```
**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |

!!Outro!!
##