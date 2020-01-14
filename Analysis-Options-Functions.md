## Project Class - Analysis Options Functions
These functions are used to get and set analysis options.

| Function | Description |
| --- | --- |
| <a href="Analysis-Options-Functions#getFlowUnits"><code>getFlowUnits</code></a> | Retrieves a project's flow units. |
| <a href="Analysis-Options-Functions#getOption"><code>getOption</code></a> | Retrieves the value of an analysis option. |
| <a href="Analysis-Options-Functions#getQualityInfo"><code>getQualityInfo</code></a> | Gets information about the type of water quality analysis requested. |
| <a href="Analysis-Options-Functions#getQualityType"><code>getQualityType</code></a> | Retrieves the type of water quality analysis to be run. |
| <a href="Analysis-Options-Functions#getTimeParameter"><code>getTimeParameter</code></a> | Retrieves the value of a time parameter. |
| <a href="Analysis-Options-Functions#setFlowUnits"><code>setFlowUnits</code></a> | Sets a project's flow units. |
| <a href="Analysis-Options-Functions#setOption"><code>setOption</code></a> | Sets the value for an anlysis option. |
| <a href="Analysis-Options-Functions#setQualityType"><code>setQualityType</code></a> | Sets the type of water quality analysis to run. |
| <a href="Analysis-Options-Functions#setTimeParameter"><code>setTimeParameter</code></a> | Sets the value of a time parameter. |


#### getFlowUnits
!!Intro!!

```typescript
getFlowUnits(): FlowUnits;
```
**Returns**

<code>Number</code>
!!Explain Return!!

!!Outro!!

##

#### getOption
!!Intro!!

```typescript
getOption(option: Option): number;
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

#### getQualityInfo
!!Intro!!

```typescript
getQualityInfo(): {
qualType: QualityType;
chemName: string;
chemUnits: string;
traceNode: number;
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

#### getQualityType
!!Intro!!

```typescript
getQualityType(): {
qualType: QualityType;
traceNode: number;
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

#### getTimeParameter
!!Intro!!

```typescript
getTimeParameter(param: TimeParameter): number;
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

#### setFlowUnits
!!Intro!!

```typescript
setFlowUnits(units: FlowUnits): void;
```
**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |

!!Outro!!

##

#### setOption
!!Intro!!

```typescript
setOption(option: Option, value: number): void;
```
**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |

!!Outro!!

##

#### setQualityType
!!Intro!!

```typescript
setQualityType(qualType: QualityType, chemName: string, chemUnits: string, traceNode: string): void;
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

#### setTimeParameter
!!Intro!!

```typescript
setTimeParameter(param: TimeParameter, value: number): void;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |


!!Outro!!
