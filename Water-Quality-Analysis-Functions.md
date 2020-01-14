## Project Class - Water Quality Analysis Functions
These functions are used to perform a water quality analysis.

| Function | Description |
| --- | --- |
| <a href="Water-Quality-Analysis-Functions#solveQ"><code>solveQ</code></a> | Runs a complete water quality simulation with results at uniform reporting intervals written to the project's binary output file. |
| <a href="Water-Quality-Analysis-Functions#openQ"><code>openQ</code></a> | Opens a project's water quality solver. |
| <a href="Water-Quality-Analysis-Functions#initQ"><code>initQ</code></a> | Initializes a network prior to running a water quality analysis. |
| <a href="Water-Quality-Analysis-Functions#runQ"><code>runQ</code></a> | Makes hydraulic and water quality results at the start of the current time period available to a project's water quality solver. |
| <a href="Water-Quality-Analysis-Functions#nextQ"><code>nextQ</code></a> | Advances a water quality simulation over the time until the next hydraulic event. |
| <a href="Water-Quality-Analysis-Functions#stepQ"><code>stepQ</code></a> | Advances a water quality simulation by a single water quality time step. |
| <a href="Water-Quality-Analysis-Functions#closeQ"><code>closeQ</code></a> | Closes the water quality solver, freeing all of its allocated memory. |



#### solveQ
!!Intro!!

```typescript
solveQ(): void;
```
!!Outro!!

##


#### openQ
!!Intro!!

```typescript
openQ(): void;
```
!!Outro!!

##

#### initQ
!!Intro!!

```typescript
initQ(initFlag: InitHydOption.Save | InitHydOption.NoSave): void;
```
**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |

!!Outro!!


##

#### runQ
!!Intro!!

```typescript
runQ(): number;
```
**Returns**

<code>Number</code>
!!Explain Return!!

!!Outro!!

##

#### nextQ
!!Intro!!

```typescript
nextQ(): number;
```
**Returns**

<code>Number</code>
!!Explain Return!!

!!Outro!!

##

#### stepQ
!!Intro!!

```typescript
stepQ(): number;
```
**Returns**

<code>Number</code>
!!Explain Return!!

!!Outro!!
##


#### closeQ
!!Intro!!

```typescript
closeQ(): void;
```
**Returns**

<code>Number</code>
!!Explain Return!!

!!Outro!!
##