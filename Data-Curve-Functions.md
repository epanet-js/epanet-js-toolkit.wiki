
## Project Class - Data Curve Functions
These functions are used for working with data curves. 

| Function | Description |
| --- | --- |
| <a href="Data-Curve-Functions#addCurve"><code>addCurve</code></a> | Adds a new data curve to a project. |
| <a href="Data-Curve-Functions#deleteCurve"><code>deleteCurve</code></a> | Deletes a data curve from a project. |
| <a href="Data-Curve-Functions#getCurveIndex"><code>getCurveIndex</code></a> | Retrieves the index of a curve given its ID name. |
| <a href="Data-Curve-Functions#getCurveId"><code>getCurveId</code></a> | Retrieves the ID name of a curve given its index. |
| <a href="Data-Curve-Functions#setCurveId"><code>setCurveId</code></a> | Changes the ID name of a data curve given its index. |
| <a href="Data-Curve-Functions#getCurveLenth"><code>getCurveLenth</code></a> | Retrieves the number of points in a curve. |
| <a href="Data-Curve-Functions#getCurveType"><code>getCurveType</code></a> | Retrieves a curve's type. |
| <a href="Data-Curve-Functions#getCurveValue"><code>getCurveValue</code></a> | Retrieves the value of a single data point for a curve. |
| <a href="Data-Curve-Functions#setCurveValue"><code>setCurveValue</code></a> | Sets the value of a single data point for a curve. |
| <a href="Data-Curve-Functions#setCurve"><code>setCurve</code></a> | assigns a set of data points to a curve. |




#### addCurve
!!Intro!!

```typescript
addCurve(id: string): void;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |

!!Outro!!
##

#### deleteCurve
!!Intro!!

```typescript
deleteCurve(index: number): void;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |

!!Outro!!
##

#### getCurveIndex
!!Intro!!

```typescript
getCurveIndex(id: string): number;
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

#### getCurveId
!!Intro!!

```typescript
getCurveId(index: number): string;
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

#### setCurveId
!!Intro!!

```typescript
setCurveId(index: number, id: string): void;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |

!!Outro!!
##

#### getCurveLenth
!!Intro!!

```typescript
getCurveLenth(index: number): number;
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

#### getCurveType
!!Intro!!

```typescript
getCurveType(index: number): CurveType;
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

#### getCurveValue
!!Intro!!

```typescript
getCurveValue(curveIndex: number, pointIndex: number): {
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

#### setCurveValue
!!Intro!!

```typescript
setCurveValue(curveIndex: number, pointIndex: number, x: number, y: number): void;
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

#### setCurve
!!Intro!!

```typescript
setCurve(index: number, xValues: number[], yValues: number[]): void;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |

!!Outro!!