### Nodal Demand Functions


```typescript

addDemand(
  nodeIndex: number,
  baseDemand: number,
  demandPattern: string,
  demandName: string
) 

deleteDemand(nodeIndex: number, demandIndex: number) 

getBaseDemand(nodeIndex: number, demandIndex: number)

getDemandIndex(nodeIndex: number, demandName: string) 

getDemandModel() 
  return {
    type: this._getValue(memory[0], 'int') as DemandModel,
    pmin: this._getValue(memory[1], 'double'),
    preq: this._getValue(memory[2], 'double'),
    pexp: this._getValue(memory[3], 'double'),
  };


getDemandName(nodeIndex: number, demandIndex: number) 

getDemandPattern(nodeIndex: number, demandIndex: number) 

getNumberOfDemands(nodeIndex: number) 

setBaseDemand(
  nodeIndex: number,
  demandIndex: number,
  baseDemand: number
) 
setDemandModel(
  type: DemandModel,
  pmin: number,
  preq: number,
  pexp: number
) 


setDemandName(
  nodeIndex: number,
  demandIdx: number,
  demandName: string
)

setDemandPattern(
  nodeIndex: number,
  demandIndex: number,
  patIndex: number
) 

```