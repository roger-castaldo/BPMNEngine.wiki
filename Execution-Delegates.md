<a name='contents'></a>
- [BeginManualTask](#T-Org-Reddragonit-BpmEngine-BeginManualTask 'Org.Reddragonit.BpmEngine.BeginManualTask')
- [BeginUserTask](#T-Org-Reddragonit-BpmEngine-BeginUserTask 'Org.Reddragonit.BpmEngine.BeginUserTask')
- [CompleteManualTask](#T-Org-Reddragonit-BpmEngine-CompleteManualTask 'Org.Reddragonit.BpmEngine.CompleteManualTask')
- [CompleteUserTask](#T-Org-Reddragonit-BpmEngine-CompleteUserTask 'Org.Reddragonit.BpmEngine.CompleteUserTask')
- [ErrorManualTask](#T-Org-Reddragonit-BpmEngine-ErrorManualTask 'Org.Reddragonit.BpmEngine.ErrorManualTask')
- [ErrorUserTask](#T-Org-Reddragonit-BpmEngine-ErrorUserTask 'Org.Reddragonit.BpmEngine.ErrorUserTask')
- [IsEventStartValid](#T-Org-Reddragonit-BpmEngine-IsEventStartValid 'Org.Reddragonit.BpmEngine.IsEventStartValid')
- [IsFlowValid](#T-Org-Reddragonit-BpmEngine-IsFlowValid 'Org.Reddragonit.BpmEngine.IsFlowValid')
- [IsProcessStartValid](#T-Org-Reddragonit-BpmEngine-IsProcessStartValid 'Org.Reddragonit.BpmEngine.IsProcessStartValid')
- [ProcessBusinessRuleTask](#T-Org-Reddragonit-BpmEngine-ProcessBusinessRuleTask 'Org.Reddragonit.BpmEngine.ProcessBusinessRuleTask')
- [ProcessRecieveTask](#T-Org-Reddragonit-BpmEngine-ProcessRecieveTask 'Org.Reddragonit.BpmEngine.ProcessRecieveTask')
- [ProcessScriptTask](#T-Org-Reddragonit-BpmEngine-ProcessScriptTask 'Org.Reddragonit.BpmEngine.ProcessScriptTask')
- [ProcessSendTask](#T-Org-Reddragonit-BpmEngine-ProcessSendTask 'Org.Reddragonit.BpmEngine.ProcessSendTask')
- [ProcessServiceTask](#T-Org-Reddragonit-BpmEngine-ProcessServiceTask 'Org.Reddragonit.BpmEngine.ProcessServiceTask')
- [ProcessTask](#T-Org-Reddragonit-BpmEngine-ProcessTask 'Org.Reddragonit.BpmEngine.ProcessTask')

<a name='T-Org-Reddragonit-BpmEngine-BeginManualTask'></a>
## BeginManualTask [#](#T-Org-Reddragonit-BpmEngine-BeginManualTask 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to be called when a Manual Task needs to be executed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| task | [T:Org.Reddragonit.BpmEngine.BeginManualTask](#T-T-Org-Reddragonit-BpmEngine-BeginManualTask 'T:Org.Reddragonit.BpmEngine.BeginManualTask') | The Manual Task to execute |

<a name='T-Org-Reddragonit-BpmEngine-BeginUserTask'></a>
## BeginUserTask [#](#T-Org-Reddragonit-BpmEngine-BeginUserTask 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to be called when a Process User Task needs to be executed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| task | [T:Org.Reddragonit.BpmEngine.BeginUserTask](#T-T-Org-Reddragonit-BpmEngine-BeginUserTask 'T:Org.Reddragonit.BpmEngine.BeginUserTask') | The User Task to be executed |

<a name='T-Org-Reddragonit-BpmEngine-CompleteManualTask'></a>
## CompleteManualTask [#](#T-Org-Reddragonit-BpmEngine-CompleteManualTask 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is called when a Manual Task has been completed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| taskID | [T:Org.Reddragonit.BpmEngine.CompleteManualTask](#T-T-Org-Reddragonit-BpmEngine-CompleteManualTask 'T:Org.Reddragonit.BpmEngine.CompleteManualTask') | The ID of the manual task being completed |

<a name='T-Org-Reddragonit-BpmEngine-CompleteUserTask'></a>
## CompleteUserTask [#](#T-Org-Reddragonit-BpmEngine-CompleteUserTask 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is called when a User Task has been completed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| taskID | [T:Org.Reddragonit.BpmEngine.CompleteUserTask](#T-T-Org-Reddragonit-BpmEngine-CompleteUserTask 'T:Org.Reddragonit.BpmEngine.CompleteUserTask') | The ID of the task completed |

<a name='T-Org-Reddragonit-BpmEngine-ErrorManualTask'></a>
## ErrorManualTask [#](#T-Org-Reddragonit-BpmEngine-ErrorManualTask 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is called when a Manual Task has been errored

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| taskID | [T:Org.Reddragonit.BpmEngine.ErrorManualTask](#T-T-Org-Reddragonit-BpmEngine-ErrorManualTask 'T:Org.Reddragonit.BpmEngine.ErrorManualTask') | The ID of the manual task that had an error |

<a name='T-Org-Reddragonit-BpmEngine-ErrorUserTask'></a>
## ErrorUserTask [#](#T-Org-Reddragonit-BpmEngine-ErrorUserTask 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is called when a User Task has an error

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| taskID | [T:Org.Reddragonit.BpmEngine.ErrorUserTask](#T-T-Org-Reddragonit-BpmEngine-ErrorUserTask 'T:Org.Reddragonit.BpmEngine.ErrorUserTask') | The ID of the task errored |

<a name='T-Org-Reddragonit-BpmEngine-IsEventStartValid'></a>
## IsEventStartValid [#](#T-Org-Reddragonit-BpmEngine-IsEventStartValid 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when determining if an Event Start is valid (i.e. can this event start)

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| Event | [T:Org.Reddragonit.BpmEngine.IsEventStartValid](#T-T-Org-Reddragonit-BpmEngine-IsEventStartValid 'T:Org.Reddragonit.BpmEngine.IsEventStartValid') | The process Event that is being checked |

<a name='T-Org-Reddragonit-BpmEngine-IsFlowValid'></a>
## IsFlowValid [#](#T-Org-Reddragonit-BpmEngine-IsFlowValid 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when determining if a Flow is a valid path

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| flow | [T:Org.Reddragonit.BpmEngine.IsFlowValid](#T-T-Org-Reddragonit-BpmEngine-IsFlowValid 'T:Org.Reddragonit.BpmEngine.IsFlowValid') | The process Flow that is being checked |

<a name='T-Org-Reddragonit-BpmEngine-IsProcessStartValid'></a>
## IsProcessStartValid [#](#T-Org-Reddragonit-BpmEngine-IsProcessStartValid 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when determining if a Process is valid to Start

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| process | [T:Org.Reddragonit.BpmEngine.IsProcessStartValid](#T-T-Org-Reddragonit-BpmEngine-IsProcessStartValid 'T:Org.Reddragonit.BpmEngine.IsProcessStartValid') | The Process that is being checked |

<a name='T-Org-Reddragonit-BpmEngine-LogException'></a>
## LogException [#](#T-Org-Reddragonit-BpmEngine-LogException 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to be called when a Log Exception is made by a process

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| assembly | [T:Org.Reddragonit.BpmEngine.LogException](#T-T-Org-Reddragonit-BpmEngine-LogException 'T:Org.Reddragonit.BpmEngine.LogException') | The AssemblyName for the source of the exception |

<a name='T-Org-Reddragonit-BpmEngine-LogLine'></a>
## LogLine [#](#T-Org-Reddragonit-BpmEngine-LogLine 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to be called when a Log Line Entry is made by a process

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| assembly | [T:Org.Reddragonit.BpmEngine.LogLine](#T-T-Org-Reddragonit-BpmEngine-LogLine 'T:Org.Reddragonit.BpmEngine.LogLine') | The AssemblyName for the source of the line |

<a name='T-Org-Reddragonit-BpmEngine-ProcessBusinessRuleTask'></a>
## ProcessBusinessRuleTask [#](#T-Org-Reddragonit-BpmEngine-ProcessBusinessRuleTask 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to process a Business Rule Task

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| task | [T:Org.Reddragonit.BpmEngine.ProcessBusinessRuleTask](#T-T-Org-Reddragonit-BpmEngine-ProcessBusinessRuleTask 'T:Org.Reddragonit.BpmEngine.ProcessBusinessRuleTask') | The Business Rule Task being processed |

<a name='T-Org-Reddragonit-BpmEngine-ProcessRecieveTask'></a>
## ProcessRecieveTask [#](#T-Org-Reddragonit-BpmEngine-ProcessRecieveTask 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to be called when a Process Recieve Task needs to be executed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| task | [T:Org.Reddragonit.BpmEngine.ProcessRecieveTask](#T-T-Org-Reddragonit-BpmEngine-ProcessRecieveTask 'T:Org.Reddragonit.BpmEngine.ProcessRecieveTask') | The Process Recieve Task to execute |

<a name='T-Org-Reddragonit-BpmEngine-ProcessScriptTask'></a>
## ProcessScriptTask [#](#T-Org-Reddragonit-BpmEngine-ProcessScriptTask 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to be called when a Process Script Task needs to be executed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| task | [T:Org.Reddragonit.BpmEngine.ProcessScriptTask](#T-T-Org-Reddragonit-BpmEngine-ProcessScriptTask 'T:Org.Reddragonit.BpmEngine.ProcessScriptTask') | The Process Script Task to execute |

<a name='T-Org-Reddragonit-BpmEngine-ProcessSendTask'></a>
## ProcessSendTask [#](#T-Org-Reddragonit-BpmEngine-ProcessSendTask 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to be called when a Process Send Task needs to be executed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| task | [T:Org.Reddragonit.BpmEngine.ProcessSendTask](#T-T-Org-Reddragonit-BpmEngine-ProcessSendTask 'T:Org.Reddragonit.BpmEngine.ProcessSendTask') | The Process Send Task to execute |

<a name='T-Org-Reddragonit-BpmEngine-ProcessServiceTask'></a>
## ProcessServiceTask [#](#T-Org-Reddragonit-BpmEngine-ProcessServiceTask 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to be called when a Process Service Task needs to be executed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| task | [T:Org.Reddragonit.BpmEngine.ProcessServiceTask](#T-T-Org-Reddragonit-BpmEngine-ProcessServiceTask 'T:Org.Reddragonit.BpmEngine.ProcessServiceTask') | The Process Service Task to execute |

<a name='T-Org-Reddragonit-BpmEngine-ProcessTask'></a>
## ProcessTask [#](#T-Org-Reddragonit-BpmEngine-ProcessTask 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to be called when a Process Task needs to be executed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| task | [T:Org.Reddragonit.BpmEngine.ProcessTask](#T-T-Org-Reddragonit-BpmEngine-ProcessTask 'T:Org.Reddragonit.BpmEngine.ProcessTask') | The Process Task to execute |
