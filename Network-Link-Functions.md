## Project Class - Network Link Functions
These functions are used for working with network links. 


| Function | Description |
| --- | --- |
| <a href="Network-Link-Functions#addLink"><code>addLink</code></a> | Adds a new link to a project. |
| <a href="Network-Link-Functions#deleteLink"><code>deleteLink</code></a> | Deletes a link from the project. |
| <a href="Network-Link-Functions#getLinkIndex"><code>getLinkIndex</code></a> | Gets the index of a link given its ID name. |
| <a href="Network-Link-Functions#getLinkId"><code>getLinkId</code></a> | Gets the ID name of a link given its index. |
| <a href="Network-Link-Functions#setLinkId"><code>setLinkId</code></a> | Changes the ID name of a link. |
| <a href="Network-Link-Functions#getLinkType"><code>getLinkType</code></a> | Retrieves a link's type. |
| <a href="Network-Link-Functions#setLinkType"><code>setLinkType</code></a> | Changes a link's type. |
| <a href="Network-Link-Functions#getLinkNodes"><code>getLinkNodes</code></a> | Gets the indexes of a link's start- and end-nodes. |
| <a href="Network-Link-Functions#setLinkNodes"><code>setLinkNodes</code></a> | Sets the indexes of a link's start- and end-nodes. |
| <a href="Network-Link-Functions#getLinkValue"><code>getLinkValue</code></a> | Retrieves a property value for a link. |
| <a href="Network-Link-Functions#setLinkValue"><code>setLinkValue</code></a> | Sets a property value for a link. |
| <a href="Network-Link-Functions#setPipeData"><code>setPipeData</code></a> | Sets a group of properties for a pipe link. |
| <a href="Network-Link-Functions#getPumpType"><code>getPumpType</code></a> | Retrieves the type of head curve used by a pump. |
| <a href="Network-Link-Functions#getHeadCurveIndex"><code>getHeadCurveIndex</code></a> | Retrieves the curve assigned to a pump's head curve. |
| <a href="Network-Link-Functions#setHeadCurveIndex"><code>setHeadCurveIndex</code></a> | Assigns a curve to a pump's head curve. |
| <a href="Network-Link-Functions#getVertexCount"><code>getVertexCount</code></a> | Retrieves the number of internal vertex points assigned to a link. |
| <a href="Network-Link-Functions#getVertex"><code>getVertex</code></a> | Retrieves the coordinate's of a vertex point assigned to a link. |
| <a href="Network-Link-Functions#setVertices"><code>setVertices</code></a> | Assigns a set of internal vertex points to a link. |


#### addLink
!!Intro!!

```typescript
addLink(id: string, linkType: LinkType, fromNode: string, toNode: string): number;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |

**Returns**

<code>Number</code>
!!Explain Return!!

!!Outro!!
##

#### deleteLink
!!Intro!!

```typescript
deleteLink(index: number, actionCode: ActionCodeType): void;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |

!!Outro!!
##

#### getLinkIndex
!!Intro!!

```typescript
getLinkIndex(id: string): number;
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

#### getLinkId
!!Intro!!

```typescript
getLinkId(index: number): string;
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

#### setLinkId
!!Intro!!

```typescript
setLinkId(index: number, newid: string): void;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |
!!Outro!!
##

#### getLinkType
!!Intro!!

```typescript
getLinkType(index: number): LinkType;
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

#### setLinkType
!!Intro!!

```typescript
setLinkType(index: number, linkType: LinkType, actionCode: ActionCodeType): number;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |

**Returns**

<code>Number</code>
!!Explain Return!!

!!Outro!!
##

#### getLinkNodes
!!Intro!!

```typescript
getLinkNodes(index: number): {
node1: number;
node2: number;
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

#### setLinkNodes
!!Intro!!

```typescript
setLinkNodes(index: number, node1: number, node2: number): void;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |

!!Outro!!
##

#### getLinkValue
!!Intro!!

```typescript
getLinkValue(index: number, property: LinkProperty): number;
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

#### setLinkValue
!!Intro!!

```typescript
setLinkValue(index: number, property: number, value: number): void;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |

!!Outro!!
##

#### setPipeData
!!Intro!!

```typescript
setPipeData(index: number, length: number, diam: number, rough: number, mloss: number): void;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |
!!Outro!!
##

#### getPumpType
!!Intro!!

```typescript
getPumpType(index: number): PumpType;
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

#### getHeadCurveIndex
!!Intro!!

```typescript
getHeadCurveIndex(linkIndex: number): number;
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

#### setHeadCurveIndex
!!Intro!!

```typescript
setHeadCurveIndex(linkIndex: number, curveIndex: number): void;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |
!!Outro!!
##

#### getVertexCount
!!Intro!!

```typescript
getVertexCount(index: number): number;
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

#### getVertex
!!Intro!!

```typescript
getVertex(index: number, vertex: number): {
x: number;
y: number;
};
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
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

#### setVertices
!!Intro!!

```typescript
setVertices(index: number, x: number[], y: number[]): void;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |

!!Outro!!
