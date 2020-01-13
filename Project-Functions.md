### Project Class - Project Functions




### runProject

 Runs a complete EPANET simulation.


```typescript
runProject(inputFile: String, reportFile: String, outputFile: String): void
```


## 

### init

 Initializes an EPANET project.

```typescript
runProject(rptFile: String, outFile: String, unitType: FlowUnits, headLosstype: HeadLossType): void
```


##

#### open
Opens an EPANET input file & reads in network data. More...

open (EN_Project ph, const char *inpFile, const char *rptFile, const char *outFile)
 
#### getCount
Retrieves the number of objects of a given type in a project.
getcount (EN_Project ph, int object, int *count)

 
gettitle (EN_Project ph, char *out_line1, char *out_line2, char *out_line3)
 Retrieves the title lines of the project. More...
 
settitle (EN_Project ph, char *line1, char *line2, char *line3)
 Sets the title lines of the project. More...
 
saveinpfile (EN_Project ph, const char *filename)
 Saves a project's data to an EPANET-formatted text file. More...
 
close (EN_Project ph)
 Closes a project and frees all of its memory. More...