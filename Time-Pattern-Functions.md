
## Project Class - Time Pattern Functions
These functions are used for working with time patterns.

| Function | Description |
| --- | --- |
| <a href="Time-Pattern-Functions#addPattern"><code>addPattern</code></a> | Adds a new time pattern to a project. |
| <a href="Time-Pattern-Functions#deletePattern"><code>deletePattern</code></a> | Deletes a time pattern from a project. |
| <a href="Time-Pattern-Functions#getPatternIndex"><code>getPatternIndex</code></a> | Retrieves the index of a time pattern given its ID name. |
| <a href="Time-Pattern-Functions#getPatternId"><code>getPatternId</code></a> | Retrieves the ID name of a time pattern given its index. |
| <a href="Time-Pattern-Functions#setPatternId"><code>setPatternId</code></a> | Changes the ID name of a time pattern given its index. |
| <a href="Time-Pattern-Functions#getPatternLenth"><code>getPatternLenth</code></a> | Retrieves the number of time periods in a time pattern. |
| <a href="Time-Pattern-Functions#getPatternValue"><code>getPatternValue</code></a> | Retrieves a time pattern's factor for a given time period. |
| <a href="Time-Pattern-Functions#setPatternValue"><code>setPatternValue</code></a> | Sets a time pattern's factor for a given time period. |
| <a href="Time-Pattern-Functions#getAveragePatternValue"><code>getAveragePatternValue</code></a> | Retrieves the average of all pattern factors in a time pattern. |
| <a href="Time-Pattern-Functions#setPattern"><code>setPattern</code></a> | Sets the pattern factors for a given time pattern. |




#### addPattern
!!Intro!!

```typescript
addPattern(id: string): void;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |

!!Outro!!
##

#### deletePattern
!!Intro!!

```typescript
deletePattern(index: number): void;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |

!!Outro!!
##

#### getPatternIndex
!!Intro!!

```typescript
getPatternIndex(id: string): number;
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

#### getPatternId
!!Intro!!

```typescript
getPatternId(index: number): string;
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

#### setPatternId
!!Intro!!

```typescript
setPatternId(index: number, id: string): void;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |

!!Outro!!
##

#### getPatternLenth
!!Intro!!

```typescript
getPatternLenth(index: number): number;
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

#### getPatternValue
!!Intro!!

```typescript
getPatternValue(index: number, period: number): number;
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

#### setPatternValue
!!Intro!!

```typescript
setPatternValue(index: number, period: number, value: number): void;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |

!!Outro!!
##

#### getAveragePatternValue
!!Intro!!

```typescript
getAveragePatternValue(index: number): number;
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

#### setPattern
!!Intro!!

```typescript
setPattern(index: number, values: number[]): void;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |

!!Outro!!
