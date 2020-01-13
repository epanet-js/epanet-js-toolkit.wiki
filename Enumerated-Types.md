
### Enumerated Types

| Enumerations |Description|
|-------------|---------|
| [SizeLimits](#SizeLimits) | Size Limts. |
| [ObjectType](#ObjectType) | Types of network objects. |
| [CountType](#CountType) | Types of objects to count. |
| [NodeType](#NodeType) | Node Types. |
| [LinkType](#LinkType) | Link types. |
| [PumpType](#PumpType) | Types of pump curves. |
| [PumpStateType](#PumpStateType) | Pump states. |
| [CurveType](#CurveType) | Types of data curves. |
| [QualityType](#QualityType) | Types of water quality analyses. |
| [SourceType](#SourceType) | Water quality source types. |
| [ControlType](#ControlType) | Simple control types. |
| [HeadLossType](#HeadLossType) | Head loss formulas. |
| [NodeProperty](#NodeProperty) | Node properties. |
| [LinkProperty](#LinkProperty) | Link properties. |
| [LinkStatusType](#LinkStatusType) | Link status. |
| [TimeParameter](#TimeParameter) | Time parameters. |
| [Option](#Option) | Simulation options. |
| [FlowUnits](#FlowUnits) | Flow units. |
| [DemandModel](#DemandModel) | Demand models. |
| [MixingModel](#MixingModel) | Tank mixing models. |
| [StatisticType](#StatisticType) | Reporting statistic choices. |
| [InitHydOption](#InitHydOption) | Hydraulic initialization options. |
| [ActionCodeType](#ActionCodeType) | Deletion action codes. |
| [AnalysisStatistic](#AnalysisStatistic) | Analysis convergence statistics. |
| [StatusReport](#StatusReport) | Status reporting levels. |
| [RuleObject](#RuleObject) | Network objects used in rule-based controls. |
| [RuleVariable](#RuleVariable) | Object variables used in rule-based controls. |
| [RuleOperator](#RuleOperator) | Comparison operators used in rule-based controls. |
| [RuleStatus](#RuleStatus) | Link status codes used in rule-based controls. |


## ActionCodeType

Deletion action codes.

These codes are used in EN_deletenode and EN_deletelink to indicate what action should be taken if the node or link being deleted appears in any simple or rule-based controls or if a deleted node has any links connected to it.

#### Enumeration Members

|  Member | Value | Description |
|  --- | --- | --- |
|  Unconditional | <code>0</code> | Delete all controls and connecing links. |
|  Conditional | <code>1</code> | Cancel object deletion if it appears in controls or has connecting links. |


## AnalysisStatistic



#### Enumeration Members

|  Member | Value | Description |
|  --- | --- | --- |
|  DeficientNodes | <code>5</code> |  |
|  DemandReduction | <code>6</code> |  |
|  Iterations | <code>0</code> |  |
|  MassBalance | <code>4</code> |  |
|  MaxFlowChange | <code>3</code> |  |
|  MaxHeadError | <code>2</code> |  |
|  RelativeError | <code>1</code> |  |


## ControlType



#### Enumeration Members

|  Member | Value | Description |
|  --- | --- | --- |
|  HiLevel | <code>1</code> |  |
|  LowLevel | <code>0</code> |  |
|  TimeOfDay | <code>3</code> |  |
|  Timer | <code>2</code> |  |


## CountType



#### Enumeration Members

|  Member | Value | Description |
|  --- | --- | --- |
|  ControlCount | <code>5</code> |  |
|  CurveCount | <code>4</code> |  |
|  LinkCount | <code>2</code> |  |
|  NodeCount | <code>0</code> |  |
|  PatCount | <code>3</code> |  |
|  RuleCount | <code>6</code> |  |
|  TankCount | <code>1</code> |  |


## CurveType



#### Enumeration Members

|  Member | Value | Description |
|  --- | --- | --- |
|  EfficCurve | <code>2</code> |  |
|  GenericCurve | <code>4</code> |  |
|  HlossCurve | <code>3</code> |  |
|  PumpCurve | <code>1</code> |  |
|  VolumeCurve | <code>0</code> |  |



## DemandModel



#### Enumeration Members

|  Member | Value | Description |
|  --- | --- | --- |
|  DDA | <code>0</code> |  |
|  PDA | <code>1</code> |  |


## FlowUnits



#### Enumeration Members

|  Member | Value | Description |
|  --- | --- | --- |
|  AFD | <code>4</code> |  |
|  CFS | <code>0</code> |  |
|  CMD | <code>9</code> |  |
|  CMH | <code>8</code> |  |
|  GPM | <code>1</code> |  |
|  IMGD | <code>3</code> |  |
|  LPM | <code>6</code> |  |
|  LPS | <code>5</code> |  |
|  MGD | <code>2</code> |  |
|  MLD | <code>7</code> |  |


## HeadLossType



#### Enumeration Members

|  Member | Value | Description |
|  --- | --- | --- |
|  CM | <code>2</code> |  |
|  DW | <code>1</code> |  |
|  HW | <code>0</code> |  |


## InitHydOption





#### Enumeration Members

|  Member | Value | Description |
|  --- | --- | --- |
|  InitFlow | <code>10</code> |  |
|  NoSave | <code>0</code> |  |
|  Save | <code>1</code> |  |
|  SaveAndInit | <code>11</code> |  |


## LinkProperty



#### Enumeration Members

|  Member | Value | Description |
|  --- | --- | --- |
|  Diameter | <code>0</code> |  |
|  Energy | <code>13</code> |  |
|  Flow | <code>8</code> |  |
|  Headloss | <code>10</code> |  |
|  InitSetting | <code>5</code> |  |
|  InitStatus | <code>4</code> |  |
|  KBulk | <code>6</code> |  |
|  KWall | <code>7</code> |  |
|  Length | <code>1</code> |  |
|  LinkPattern | <code>15</code> |  |
|  LinkQual | <code>14</code> |  |
|  MinorLoss | <code>3</code> |  |
|  PumpECost | <code>21</code> |  |
|  PumpECurve | <code>20</code> |  |
|  PumpEffic | <code>17</code> |  |
|  PumpEPat | <code>22</code> |  |
|  PumpHCurve | <code>19</code> |  |
|  PumpPower | <code>18</code> |  |
|  PumpState | <code>16</code> |  |
|  Roughness | <code>2</code> |  |
|  Setting | <code>12</code> |  |
|  Status | <code>11</code> |  |
|  Velocity | <code>9</code> |  |



## LinkStatusType



#### Enumeration Members

|  Member | Value | Description |
|  --- | --- | --- |
|  Closed | <code>0</code> |  |
|  Open | <code>1</code> |  |


## LinkType



#### Enumeration Members

|  Member | Value | Description |
|  --- | --- | --- |
|  CVPipe | <code>0</code> |  |
|  FCV | <code>6</code> |  |
|  GPV | <code>8</code> |  |
|  PBV | <code>5</code> |  |
|  Pipe | <code>1</code> |  |
|  PRV | <code>3</code> |  |
|  PSV | <code>4</code> |  |
|  Pump | <code>2</code> |  |
|  TCV | <code>7</code> |  |

## MixingModel



#### Enumeration Members

|  Member | Value | Description |
|  --- | --- | --- |
|  FIFO | <code>2</code> |  |
|  LIFO | <code>3</code> |  |
|  Mix1 | <code>0</code> |  |
|  Mix2 | <code>1</code> |  |


## NodeProperty



#### Enumeration Members

|  Member | Value | Description |
|  --- | --- | --- |
|  BaseDemand | <code>1</code> |  |
|  CanOverFlow | <code>26</code> |  |
|  Demand | <code>9</code> |  |
|  DemandDeficit | <code>27</code> |  |
|  Elevation | <code>0</code> |  |
|  Emitter | <code>3</code> |  |
|  Head | <code>10</code> |  |
|  Initqual | <code>4</code> |  |
|  InitVolume | <code>14</code> |  |
|  MaxLevel | <code>21</code> |  |
|  MaxVolume | <code>25</code> |  |
|  MinLevel | <code>20</code> |  |
|  MinVolume | <code>18</code> |  |
|  MixFraction | <code>22</code> |  |
|  MixModel | <code>15</code> |  |
|  MixZoneVol | <code>16</code> |  |
|  Pattern | <code>2</code> |  |
|  Pressure | <code>11</code> |  |
|  Quality | <code>12</code> |  |
|  SourceMass | <code>13</code> |  |
|  SourcePat | <code>6</code> |  |
|  SourceQual | <code>5</code> |  |
|  SourceType | <code>7</code> |  |
|  TankDiam | <code>17</code> |  |
|  TankKBulk | <code>23</code> |  |
|  TankLevel | <code>8</code> |  |
|  TankVolume | <code>24</code> |  |
|  VolCurve | <code>19</code> |  |

## NodeType



#### Enumeration Members

|  Member | Value | Description |
|  --- | --- | --- |
|  Junction | <code>0</code> |  |
|  Reservoir | <code>1</code> |  |
|  Tank | <code>2</code> |  |


## ObjectType


#### Enumeration Members

|  Member | Value | Description |
|  --- | --- | --- |
|  Control | <code>4</code> |  |
|  Curve | <code>3</code> |  |
|  Link | <code>1</code> |  |
|  Node | <code>0</code> |  |
|  Rule | <code>5</code> |  |
|  TimePat | <code>2</code> |  |

## Option



#### Enumeration Members

|  Member | Value | Description |
|  --- | --- | --- |
|  Accuracy | <code>1</code> |  |
|  BulkOrder | <code>19</code> |  |
|  CheckFreq | <code>15</code> |  |
|  ConcenLimit | <code>22</code> |  |
|  DampLimit | <code>17</code> |  |
|  DemandCharge | <code>11</code> |  |
|  DemandMult | <code>4</code> |  |
|  Emitexpon | <code>3</code> |  |
|  FlowChange | <code>6</code> |  |
|  GlobalEffic | <code>8</code> |  |
|  GlobalPattern | <code>10</code> |  |
|  GlobalPrice | <code>9</code> |  |
|  HeadError | <code>5</code> |  |
|  HeadlossForm | <code>7</code> |  |
|  MaxCheck | <code>16</code> |  |
|  SpDiffus | <code>18</code> |  |
|  SpGravity | <code>12</code> |  |
|  SpViscos | <code>13</code> |  |
|  TankOrder | <code>21</code> |  |
|  Tolerance | <code>2</code> |  |
|  Trials | <code>0</code> |  |
|  Unbalanced | <code>14</code> |  |
|  WallOrder | <code>20</code> |  |

## PumpStateType



#### Enumeration Members

|  Member | Value | Description |
|  --- | --- | --- |
|  PumpClosed | <code>2</code> |  |
|  PumpOpen | <code>3</code> |  |
|  PumpXFlow | <code>5</code> |  |
|  PumpXHead | <code>0</code> |  |


## PumpType



#### Enumeration Members

|  Member | Value | Description |
|  --- | --- | --- |
|  ConstHP | <code>0</code> |  |
|  Custom | <code>2</code> |  |
|  NoCurve | <code>3</code> |  |
|  PowerFunc | <code>1</code> |  |


## QualityType



#### Enumeration Members

|  Member | Value | Description |
|  --- | --- | --- |
|  Age | <code>2</code> |  |
|  Chem | <code>1</code> |  |
|  None | <code>0</code> |  |
|  Trace | <code>3</code> |  |


## RuleObject



#### Enumeration Members

|  Member | Value | Description |
|  --- | --- | --- |
|  Link | <code>7</code> |  |
|  Node | <code>6</code> |  |
|  System | <code>8</code> |  |

## RuleOperator


#### Enumeration Members

|  Member | Value | Description |
|  --- | --- | --- |
|  Above | <code>9</code> |  |
|  Below | <code>8</code> |  |
|  EqualTo | <code>0</code> |  |
|  GreaterOrEqualTo | <code>3</code> |  |
|  GreaterThan | <code>5</code> |  |
|  Is | <code>6</code> |  |
|  LessOrEqualTo | <code>2</code> |  |
|  LessThan | <code>4</code> |  |
|  Not | <code>7</code> |  |
|  NotEqualTo | <code>1</code> |  |




## RuleStatus



#### Enumeration Members

|  Member | Value | Description |
|  --- | --- | --- |
|  IsActive | <code>3</code> |  |
|  IsClosed | <code>2</code> |  |
|  IsOpen | <code>1</code> |  |


## RuleVariable



#### Enumeration Members

|  Member | Value | Description |
|  --- | --- | --- |
|  ClockTime | <code>10</code> |  |
|  Demand | <code>0</code> |  |
|  DrainTime | <code>12</code> |  |
|  FillTime | <code>11</code> |  |
|  Flow | <code>5</code> |  |
|  Grade | <code>2</code> |  |
|  Head | <code>1</code> |  |
|  Level | <code>3</code> |  |
|  Power | <code>8</code> |  |
|  Pressure | <code>4</code> |  |
|  Setting | <code>7</code> |  |
|  Status | <code>6</code> |  |
|  Time | <code>9</code> |  |



## SizeLimits



#### Enumeration Members

|  Member | Value | Description |
|  --- | --- | --- |
|  MaxId | <code>31</code> |  |
|  MaxMsg | <code>255</code> |  |


## SourceType



#### Enumeration Members

|  Member | Value | Description |
|  --- | --- | --- |
|  Concen | <code>0</code> |  |
|  FlowPaced | <code>3</code> |  |
|  Mass | <code>1</code> |  |
|  SetPoint | <code>2</code> |  |



## StatisticType



#### Enumeration Members

|  Member | Value | Description |
|  --- | --- | --- |
|  Average | <code>1</code> |  |
|  Maximum | <code>3</code> |  |
|  Minimum | <code>2</code> |  |
|  Range | <code>4</code> |  |
|  Series | <code>0</code> |  |


## StatusReport



#### Enumeration Members

|  Member | Value | Description |
|  --- | --- | --- |
|  FullReport | <code>2</code> |  |
|  NoReport | <code>0</code> |  |
|  NormalReport | <code>1</code> |  |




## TimeParameter



#### Enumeration Members

|  Member | Value | Description |
|  --- | --- | --- |
|  Duration | <code>0</code> |  |
|  HaltFlag | <code>13</code> |  |
|  HTime | <code>11</code> |  |
|  HydStep | <code>1</code> |  |
|  NextEvent | <code>14</code> |  |
|  NextEventTank | <code>15</code> |  |
|  PatternStart | <code>4</code> |  |
|  PatternStep | <code>3</code> |  |
|  Periods | <code>9</code> |  |
|  QTime | <code>12</code> |  |
|  QualStep | <code>2</code> |  |
|  ReportStart | <code>6</code> |  |
|  ReportStep | <code>5</code> |  |
|  RuleStep | <code>7</code> |  |
|  StartTime | <code>10</code> |  |
|  Statistic | <code>8</code> |  |

