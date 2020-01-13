### Network Link Functions


```typescript

addLink(
  id: string,
  linkType: LinkType,
  fromNode: string,
  toNode: string
) 

deleteLink(index: number, actionCode: ActionCodeType)

getLinkIndex(id: string)

getLinkId(index: number) 

setLinkId(index: number, newid: string) 

getLinkType(index: number): LinkType 

setLinkType(
  index: number,
  linkType: LinkType,
  actionCode: ActionCodeType
) 

getLinkNodes(index: number) {
  return {
    node1: this._getValue(memory[0], 'int'),
    node2: this._getValue(memory[1], 'int'),
  };
}

setLinkNodes(index: number, node1: number, node2: number) 

getLinkValue(index: number, property: LinkProperty)

setLinkValue(index: number, property: number, value: number) 

setPipeData(
  index: number,
  length: number,
  diam: number,
  rough: number,
  mloss: number
) 

getPumpType(index: number): PumpType 

getHeadCurveIndex(linkIndex: number)

setHeadCurveIndex(linkIndex: number, curveIndex: number) 

getVertexCount(index: number) tValue(memory[0], 'int');
}

getVertex(index: number, vertex: number) {
  return {
    x: this._getValue(memory[0], 'double'),
    y: this._getValue(memory[1], 'double'),
  };
}

setVertices(index: number, x: number[], y: number[]) 

```