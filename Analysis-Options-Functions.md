### Analysis Options Functions

```typescript

getFlowUnits(): FlowUnits 

getOption(option: Option): number 

getQualityInfo() {
  return {
    qualType: this._getValue(memory[0], 'int') as QualityType,
    chemName: this._getValue(memory[1], 'char'),
    chemUnits: this._getValue(memory[2], 'char'),
    traceNode: this._getValue(memory[3], 'int'),
  };
}

getQualityType() {

  return {
    qualType: this._getValue(memory[0], 'int') as QualityType,
    traceNode: this._getValue(memory[1], 'int'),
  };
}

getTimeParameter(param: TimeParameter): number 

setFlowUnits(units: FlowUnits) 

setOption(option: Option, value: number) 

setQualityType(
  qualType: QualityType,
  chemName: string,
  chemUnits: string,
  traceNode: string
) 

setTimeParameter(param: TimeParameter, value: number)

```