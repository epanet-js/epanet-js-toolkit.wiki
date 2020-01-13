### Data Curve Functions


```typescript

addCurve(id: string) 

deleteCurve(index: number) 



getCurveIndex(id: string) 


getCurveId(index: number) 


setCurveId(index: number, id: string) 


getCurveLenth(index: number) 


getCurveType(index: number): CurveType 


getCurveValue(curveIndex: number, pointIndex: number) {
  return {
    x: this._getValue(memory[0], 'double'),
    y: this._getValue(memory[1], 'double'),
  };
}

setCurveValue(
  curveIndex: number,
  pointIndex: number,
  x: number,
  y: number
) 
setCurve(index: number, xValues: number[], yValues: number[]) 

```