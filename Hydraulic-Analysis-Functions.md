## Project Class - Hydraulic Analysis Functions
These functions are used to perform a hydraulic analysis.

| Function | Description |
| --- | --- |
| <a href="#solveH"><code>solveH</code></a> | Runs a complete hydraulic simulation with results for all time periods written to a temporary hydraulics file. |
| <a href="#useHydFile"><code>useHydFile</code></a> | Uses a previously saved binary hydraulics file to supply a project's hydraulics. |
| <a href="#openH"><code>openH</code></a> | Opens a project's hydraulic solver. |
| <a href="#initH"><code>initH</code></a> | Initializes a network prior to running a hydraulic analysis. |
| <a href="#runH"><code>runH</code></a> | Computes a hydraulic solution for the current point in time. |
| <a href="#nextH"><code>nextH</code></a> | Determines the length of time until the next hydraulic event occurs in an extended period simulation. |
| <a href="#saveH"><code>saveH</code></a> | Transfers a project's hydraulics results from its temporary hydraulics file to its binary output file, where results are only reported at uniform reporting intervals. |
| <a href="#saveHydFile"><code>saveHydFile</code></a> | Saves a project's temporary hydraulics file to disk. |
| <a href="#closeH"><code>closeH</code></a> | Closes the hydraulic solver freeing all of its allocated memory. |



```js

solveH(): void

useHydFile(filename: string): void

openH(): void

initH(initFlag: Number): void

runH(): Number

nextH(): Number

saveH(): void

saveHydFile( filename: string): void

closeH(): void

```