### Network Node Functions


```typescript


  addNode(id: string, nodeType: NodeType) 

  deleteNode(index: number, actionCode: ActionCodeType)

  getNodeIndex(id: string) 

  getNodeId(index: number) 

  setNodeId(index: number, newid: string) 

  getNodeType(index: number): NodeType 

  getNodeValue(index: number, property: NodeProperty) 

  setNodeValue(
    index: number,
    property: NodeProperty,
    value: number
  ) 

  setJunctionData(
    index: number,
    elev: number,
    dmnd: number,
    dmndpat: string
  ) 

  setTankData(
    index: number,
    elev: number,
    initlvl: number,
    minlvl: number,
    maxlvl: number,
    diam: number,
    minvol: number,
    volcurve: string
  ) 

  getCoordinates(index: number) {
    return {
      x: this._getValue(memory[0], 'double'),
      y: this._getValue(memory[1], 'double'),
    };
  }

  setCoordinates(index: number, x: number, y: number) 

```