## Simple Control Functions
These functions are used for working with simple conditional controls. 

| Function | Description |
| --- | --- |
| <a href="Simple-Control-Functions#addControl"><code>addControl</code></a> | Adds a new simple control to a project. |
| <a href="Simple-Control-Functions#deleteControl"><code>deleteControl</code></a> | Deletes an existing simple control. |
| <a href="Simple-Control-Functions#getControl"><code>getControl</code></a> | Retrieves the properties of a simple control. |
| <a href="Simple-Control-Functions#setControl"><code>setControl</code></a> | Sets the properties of an existing simple control. |


#### addControl
!!Intro!!

```typescript
addControl(type: ControlType, linkIndex: number, setting: number, nodeIndex: number, level: number): number;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |
|  | <code> </code> |  |

**Returns**

<code>Number</code>
!!Explain Return!!

!!Outro!!
##

#### deleteControl
!!Intro!!

```typescript
deleteControl(index: number): void;
```

**Parameters**

|  Parameter | Type | Description |
|  --- | --- | --- |
|  | <code> </code> |  |

!!Outro!!
##

#### getControl
!!Intro!!

```typescript
getControl(index: number): {
type: ControlType;
linkIndex: number;
setting: number;
nodeIndex: number;
level: number;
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

#### setControl
!!Intro!!

```typescript
setControl(index: number, type: ControlType, linkIndex: number, setting: number, nodeIndex: number, level: number): void;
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

!!Outro!!
