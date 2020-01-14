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
Runs a complete water quality simulation with results at uniform reporting intervals written to the project's binary output file.

```typescript
solveQ(): void;
```

A hydraulic analysis must have been run and saved to a hydraulics file before calling EN_solveQ. This function will not allow one to examine intermediate water quality results as they are generated. It can be followed by a call to EN_report to write all hydraulic and water quality results to a formatted report file.

One can instead use the EN_openQ - EN_initQ - EN_runQ - EN_nextQ - EN_closeQ sequence to gain access to water quality results at intermediate time periods.

##


#### openQ

Opens a project's water quality solver.

```typescript
openQ(): void;
```

Call EN_openQ prior to running the first water quality analysis using an EN_initQ - EN_runQ - EN_nextQ (or EN_stepQ) sequence. Multiple water quality analyses can be made before calling EN_closeQ to close the water quality solver.

Do not call this function if a complete water quality analysis will be made using EN_solveQ.



##

#### initQ

Initializes a network prior to running a water quality analysis.


```typescript
initQ(initFlag: InitHydOption.Save | InitHydOption.NoSave): void;
```
**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
| initFlag | <code>InitHydOption.Save </code> <code>InitHydOption.NoSave </code> | set to EN_SAVE (1) if results are to be saved to the project's binary output file, or to EN_NOSAVE (0) if not. |


Call EN_initQ prior to running a water quality analysis using EN_runQ in conjunction with either EN_nextQ or EN_stepQ.

EN_openQ must have been called prior to calling EN_initQ.

Do not call EN_initQ if a complete water quality analysis will be made using EN_solveQ.

##

#### runQ


Makes hydraulic and water quality results at the start of the current time period available to a project's water quality solver.

```typescript
runQ(): number;
```
**Returns**

<code>Number</code>
current simulation time in seconds.


Use EN_runQ along with EN_nextQ in a loop to access water quality results at the start of each hydraulic period in an extended period simulation. Or use it in a loop with EN_stepQ to access results at the start of each water quality time step. See each of these functions for examples of how to code such loops.

EN_initQ must have been called prior to running an EN_runQ - EN_nextQ (or EN_stepQ) loop.

The current time of the simulation is determined from information saved with the hydraulic analysis that preceded the water quality analysis. Treat it as a read-only variable.
##

#### nextQ
Advances a water quality simulation over the time until the next hydraulic event.



```typescript
nextQ(): number;
```
**Returns**

<code>Number</code>
time (in seconds) until the next hydraulic event or 0 if at the end of the full simulation duration.

This function is used in a loop with EN_runQ to perform an extended period water quality analysis. It reacts and routes a project's water quality constituent over a time step determined by when the next hydraulic event occurs. Use EN_stepQ instead if you wish to generate results over each water quality time step.

The value of tStep is determined from information produced by the hydraulic analysis that preceded the water quality analysis. Treat it as a read-only variable.

##

#### stepQ


Advances a water quality simulation by a single water quality time step.


```typescript
stepQ(): number;
```
**Returns**

<code>Number</code>
time left (in seconds) to the overall simulation duration.

This function is used in a loop with EN_runQ to perform an extended period water quality simulation. It allows one to generate water quality results at each water quality time step of the simulation, rather than over each hydraulic event period as with EN_nextQ.

Use the argument timeLeft to determine when no more calls to EN_runQ are needed because the end of the simulation period has been reached (i.e., when timeLeft = 0).

##


#### closeQ


Closes the water quality solver, freeing all of its allocated memory.


```typescript
closeQ(): void;
```


Call EN_closeQ after all water quality analyses have been made using the EN_initQ - EN_runQ - EN_nextQ (or EN_stepQ) sequence of function calls.

Do not call this function if EN_solveQ is being used.
##