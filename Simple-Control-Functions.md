### Simple Control Functions



```typescript

addControl(
  type: ControlType,
  linkIndex: number,
  setting: number,
  nodeIndex: number,
  level: number
) 

deleteControl(index: number) 

getControl(index: number) {
  return {
    type: this._getValue(memory[0], 'int') as ControlType,
    linkIndex: this._getValue(memory[1], 'int'),
    setting: this._getValue(memory[2], 'double'),
    nodeIndex: this._getValue(memory[3], 'int'),
    level: this._getValue(memory[4], 'double'),
  };
}

setControl(
  index: number,
  type: ControlType,
  linkIndex: number,
  setting: number,
  nodeIndex: number,
  level: number
)

```