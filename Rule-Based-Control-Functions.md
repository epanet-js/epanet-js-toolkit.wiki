
## Project Class - Rule-Based Control Functions
These functions are used for working with rule-based controls.

| Function | Description |
| --- | --- |
| <a href="Rule-Based-Control-Functions#addRule"><code>addRule</code></a> | Adds a new rule-based control to a project. |
| <a href="Rule-Based-Control-Functions#deleteRule"><code>deleteRule</code></a> | Deletes an existing rule-based control. |
| <a href="Rule-Based-Control-Functions#getRule"><code>getRule</code></a> | Retrieves summary information about a rule-based control. |
| <a href="Rule-Based-Control-Functions#getRuleId"><code>getRuleId</code></a> | Gets the ID name of a rule-based control given its index. |
| <a href="Rule-Based-Control-Functions#getPremise"><code>getPremise</code></a> | Gets the properties of a premise in a rule-based control. |
| <a href="Rule-Based-Control-Functions#setPremise"><code>setPremise</code></a> | Sets the properties of a premise in a rule-based control. |
| <a href="Rule-Based-Control-Functions#setPremiseIndex"><code>setPremiseIndex</code></a> | Sets the index of an object in a premise of a rule-based control. |
| <a href="Rule-Based-Control-Functions#setPremiseStatus"><code>setPremiseStatus</code></a> | Sets the status being compared to in a premise of a rule-based control. |
| <a href="Rule-Based-Control-Functions#setPremiseValue"><code>setPremiseValue</code></a> | Sets the value in a premise of a rule-based control. |
| <a href="Rule-Based-Control-Functions#getThenAction"><code>getThenAction</code></a> | Gets the properties of a THEN action in a rule-based control. |
| <a href="Rule-Based-Control-Functions#setThenAction"><code>setThenAction</code></a> | Sets the properties of a THEN action in a rule-based control. |
| <a href="Rule-Based-Control-Functions#getElseAction"><code>getElseAction</code></a> | Gets the properties of an ELSE action in a rule-based control. |
| <a href="Rule-Based-Control-Functions#setElseAction"><code>setElseAction</code></a> | Sets the properties of an ELSE action in a rule-based control. |
| <a href="Rule-Based-Control-Functions#setRulePriority"><code>setRulePriority</code></a> | Sets the priority of a rule-based control. |



#### addRule
!!Intro!!

```typescript
addRule(rule: string): void;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |

!!Outro!!
##

#### deleteRule
!!Intro!!

```typescript
deleteRule(index: number): void;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |

!!Outro!!
##

#### getRule
!!Intro!!

```typescript
getRule(index: number): {
premiseCount: number;
thenActionCount: number;
elseActionCount: number;
priority: number;
};
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |

**Returns**

<code>Object</code>

```typescript
{
}

```


|  Property | Type | Description |
|  --- | --- | --- |
|  | <code></code> | |

!!Outro!!
##

#### getRuleId
!!Intro!!

```typescript
getRuleId(index: number): string;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |

**Returns**

<code>Number</code>
!!Explain Return!!

!!Outro!!
##

#### getPremise
!!Intro!!

```typescript
getPremise(ruleIndex: number, premiseIndex: number): {
logop: number;
object: RuleObject;
objIndex: number;
variable: RuleVariable;
relop: RuleOperator;
status: RuleStatus;
value: number;
};
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |

**Returns**

<code>Object</code>

```typescript
{
}

```


|  Property | Type | Description |
|  --- | --- | --- |
|  | <code></code> | |

!!Outro!!
##

#### setPremise
!!Intro!!

```typescript
setPremise(ruleIndex: number, premiseIndex: number, logop: number, object: RuleObject, objIndex: number, variable: RuleVariable, relop: RuleOperator, status: RuleStatus, value: number): void;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |

!!Outro!!

##

#### setPremiseIndex
!!Intro!!

```typescript
setPremiseIndex(ruleIndex: number, premiseIndex: number, objIndex: number): void;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |

!!Outro!!
##

#### setPremiseStatus
!!Intro!!

```typescript
setPremiseStatus(ruleIndex: number, premiseIndex: number, status: RuleStatus): void;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |

!!Outro!!
##

#### setPremiseValue
!!Intro!!

```typescript
setPremiseValue(ruleIndex: number, premiseIndex: number, value: number): void;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |

!!Outro!!
##

#### getThenAction
!!Intro!!

```typescript
getThenAction(ruleIndex: number, actionIndex: number): {
linkIndex: number;
status: RuleStatus;
setting: number;
};
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |

**Returns**

<code>Object</code>

```typescript
{
}

```


|  Property | Type | Description |
|  --- | --- | --- |
|  | <code></code> | |

!!Outro!!
##

#### setThenAction
!!Intro!!

```typescript
setThenAction(ruleIndex: number, actionIndex: number, linkIndex: number, status: RuleStatus, setting: number): void;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |

!!Outro!!
##

#### getElseAction
!!Intro!!

```typescript
getElseAction(ruleIndex: number, actionIndex: number): {
linkIndex: number;
status: RuleStatus;
setting: number;
};
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |

**Returns**

<code>Object</code>

```typescript
{
}

```


|  Property | Type | Description |
|  --- | --- | --- |
|  | <code></code> | |

!!Outro!!
##

#### setElseAction
!!Intro!!

```typescript
setElseAction(ruleIndex: number, actionIndex: number, linkIndex: number, status: RuleStatus, setting: number): void;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |

!!Outro!!
##

#### setRulePriority
!!Intro!!

```typescript
setRulePriority(index: number, priority: number): void;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |

!!Outro!!