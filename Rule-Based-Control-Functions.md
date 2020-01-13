### Rule-Based Control Functions


```typescript
addRule(rule: string)



deleteRule(index: number) 

getRule(index: number) {
  return {
    premiseCount: this._getValue(memory[0], 'int'),
    thenActionCount: this._getValue(memory[1], 'int'),
    elseActionCount: this._getValue(memory[2], 'int'),
    priority: this._getValue(memory[3], 'double'),
  };
}

getRuleId(index: number) 

getPremise(ruleIndex: number, premiseIndex: number) {
  return {
    logop: this._getValue(memory[0], 'int'),
    object: this._getValue(memory[1], 'int') as RuleObject,
    objIndex: this._getValue(memory[2], 'int'),
    variable: this._getValue(memory[3], 'int') as RuleVariable,
    relop: this._getValue(memory[4], 'int') as RuleOperator,
    status: this._getValue(memory[5], 'int') as RuleStatus,
    value: this._getValue(memory[6], 'double'),
  };
}

setPremise(
  
  ruleIndex: number,
  premiseIndex: number,
  logop: number,
  object: RuleObject,
  objIndex: number,
  variable: RuleVariable,
  relop: RuleOperator,
  status: RuleStatus,
  value: number
) 

setPremiseIndex(
  ruleIndex: number,
  premiseIndex: number,
  objIndex: number
) 

setPremiseStatus(
  ruleIndex: number,
  premiseIndex: number,
  status: RuleStatus
) 

setPremiseValue(
  ruleIndex: number,
  premiseIndex: number,
  value: number
) 

getThenAction(ruleIndex: number, actionIndex: number) {
  return {
    linkIndex: this._getValue(memory[0], 'int'),
    status: this._getValue(memory[1], 'int') as RuleStatus,
    setting: this._getValue(memory[2], 'double'),
  };
}

setThenAction(
  ruleIndex: number,
  actionIndex: number,
  linkIndex: number,
  status: RuleStatus,
  setting: number
) 

getElseAction(ruleIndex: number, actionIndex: number) {
  return {
    linkIndex: this._getValue(memory[0], 'int'),
    status: this._getValue(memory[1], 'int') as RuleStatus,
    setting: this._getValue(memory[2], 'double'),
  };
}

setElseAction(
  ruleIndex: number,
  actionIndex: number,
  linkIndex: number,
  status: RuleStatus,
  setting: number
) 

setRulePriority(index: number, priority: number) 


```