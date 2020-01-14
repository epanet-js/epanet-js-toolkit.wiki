## Project Class - Reporting Functions
These functions are used to report simulation results.

| Function | Description |
| --- | --- |
| <a href="Reporting-Functions#writeLine"><code>writeLine</code></a> | Writes a line of text to a project's report file. |
| <a href="Reporting-Functions#report"><code>report</code></a> | Writes simulation results in a tabular format to a project's report file. |
| <a href="Reporting-Functions#copyReport"><code>copyReport</code></a> | Copies the current contents of a project's report file to another file. |
| <a href="Reporting-Functions#clearReport"><code>clearReport</code></a> | Clears the contents of a project's report file. |
| <a href="Reporting-Functions#resetReport"><code>resetReport</code></a> | Resets a project's report options to their default values. |
| <a href="Reporting-Functions#setReport"><code>setReport</code></a> | Processes a reporting format command. |
| <a href="Reporting-Functions#setStatusReport"><code>setStatusReport</code></a> | Sets the level of hydraulic status reporting. |
| <a href="Reporting-Functions#getStatistic"><code>getStatistic</code></a> | Retrieves a particular simulation statistic. |
| <a href="Reporting-Functions#getResultIndex"><code>getResultIndex</code></a> | Retrieves the order in which a node or link appears in an output file. |


#### writeLine
!!Intro!!

```typescript
writeLine(line: string): void;
```
**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |

!!Outro!!

##

#### report
!!Intro!!

```typescript
report(): void;
```
!!Outro!!

##

#### copyReport
!!Intro!!

```typescript
copyReport(filename: string): void;
```
**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |

!!Outro!!

##

#### clearReport
!!Intro!!

```typescript
clearReport(): void;
```
!!Outro!!

##

#### resetReport
!!Intro!!

```typescript
resetReport(): void;
```
!!Outro!!

##

#### setReport
!!Intro!!

```typescript
setReport(format: string): void;
```
**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |

!!Outro!!

##

#### setStatusReport
!!Intro!!

```typescript
setStatusReport(level: StatusReport): void;
```
**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |

!!Outro!!

##

#### getStatistic
!!Intro!!

```typescript
getStatistic(type: AnalysisStatistic): number;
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


#### getResultIndex
!!Intro!!

```typescript
getResultIndex(type: ObjectType.Node | ObjectType.Link, index: number): number;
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
