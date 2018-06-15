<a name='contents'></a>
- [OnEventCompleted](#T-Org-Reddragonit-BpmEngine-OnEventCompleted 'Org.Reddragonit.BpmEngine.OnEventCompleted')
- [OnEventError](#T-Org-Reddragonit-BpmEngine-OnEventError 'Org.Reddragonit.BpmEngine.OnEventError')
- [OnEventStarted](#T-Org-Reddragonit-BpmEngine-OnEventStarted 'Org.Reddragonit.BpmEngine.OnEventStarted')
- [OnGatewayCompleted](#T-Org-Reddragonit-BpmEngine-OnGatewayCompleted 'Org.Reddragonit.BpmEngine.OnGatewayCompleted')
- [OnGatewayError](#T-Org-Reddragonit-BpmEngine-OnGatewayError 'Org.Reddragonit.BpmEngine.OnGatewayError')
- [OnGatewayStarted](#T-Org-Reddragonit-BpmEngine-OnGatewayStarted 'Org.Reddragonit.BpmEngine.OnGatewayStarted')
- [OnMessageFlowCompleted](#T-Org-Reddragonit-BpmEngine-OnMessageFlowCompleted 'Org.Reddragonit.BpmEngine.OnMessageFlowCompleted')
- [OnProcessCompleted](#T-Org-Reddragonit-BpmEngine-OnProcessCompleted 'Org.Reddragonit.BpmEngine.OnProcessCompleted')
- [OnProcessError](#T-Org-Reddragonit-BpmEngine-OnProcessError 'Org.Reddragonit.BpmEngine.OnProcessError')
- [OnProcessStarted](#T-Org-Reddragonit-BpmEngine-OnProcessStarted 'Org.Reddragonit.BpmEngine.OnProcessStarted')
- [OnSequenceFlowCompleted](#T-Org-Reddragonit-BpmEngine-OnSequenceFlowCompleted 'Org.Reddragonit.BpmEngine.OnSequenceFlowCompleted')
- [OnStateChange](#T-Org-Reddragonit-BpmEngine-OnStateChange 'Org.Reddragonit.BpmEngine.OnStateChange')
- [OnSubProcessCompleted](#T-Org-Reddragonit-BpmEngine-OnSubProcessCompleted 'Org.Reddragonit.BpmEngine.OnSubProcessCompleted')
- [OnSubProcessError](#T-Org-Reddragonit-BpmEngine-OnSubProcessError 'Org.Reddragonit.BpmEngine.OnSubProcessError')
- [OnSubProcessStarted](#T-Org-Reddragonit-BpmEngine-OnSubProcessStarted 'Org.Reddragonit.BpmEngine.OnSubProcessStarted')
- [OnTaskCompleted](#T-Org-Reddragonit-BpmEngine-OnTaskCompleted 'Org.Reddragonit.BpmEngine.OnTaskCompleted')
- [OnTaskError](#T-Org-Reddragonit-BpmEngine-OnTaskError 'Org.Reddragonit.BpmEngine.OnTaskError')
- [OnTaskStarted](#T-Org-Reddragonit-BpmEngine-OnTaskStarted 'Org.Reddragonit.BpmEngine.OnTaskStarted')

<a name='T-Org-Reddragonit-BpmEngine-OnEventCompleted'></a>
## OnEventCompleted [#](#T-Org-Reddragonit-BpmEngine-OnEventCompleted 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when an Event is completed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| Event | [T:Org.Reddragonit.BpmEngine.OnEventCompleted](#T-T-Org-Reddragonit-BpmEngine-OnEventCompleted 'T:Org.Reddragonit.BpmEngine.OnEventCompleted') | The process Event completing |

<a name='T-Org-Reddragonit-BpmEngine-OnEventError'></a>
## OnEventError [#](#T-Org-Reddragonit-BpmEngine-OnEventError 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when an Event has an Error

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| Event | [T:Org.Reddragonit.BpmEngine.OnEventError](#T-T-Org-Reddragonit-BpmEngine-OnEventError 'T:Org.Reddragonit.BpmEngine.OnEventError') | The process Event having an error |

<a name='T-Org-Reddragonit-BpmEngine-OnEventStarted'></a>
## OnEventStarted [#](#T-Org-Reddragonit-BpmEngine-OnEventStarted 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when an Event is started

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| Event | [T:Org.Reddragonit.BpmEngine.OnEventStarted](#T-T-Org-Reddragonit-BpmEngine-OnEventStarted 'T:Org.Reddragonit.BpmEngine.OnEventStarted') | The process Event starting |

<a name='T-Org-Reddragonit-BpmEngine-OnGatewayCompleted'></a>
## OnGatewayCompleted [#](#T-Org-Reddragonit-BpmEngine-OnGatewayCompleted 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a process Gateway is completed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| gateway | [T:Org.Reddragonit.BpmEngine.OnGatewayCompleted](#T-T-Org-Reddragonit-BpmEngine-OnGatewayCompleted 'T:Org.Reddragonit.BpmEngine.OnGatewayCompleted') | The process Gateway that completed |

<a name='T-Org-Reddragonit-BpmEngine-OnGatewayError'></a>
## OnGatewayError [#](#T-Org-Reddragonit-BpmEngine-OnGatewayError 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a process Gateway has an Error

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| gateway | [T:Org.Reddragonit.BpmEngine.OnGatewayError](#T-T-Org-Reddragonit-BpmEngine-OnGatewayError 'T:Org.Reddragonit.BpmEngine.OnGatewayError') | The process Gateway that had an error |

<a name='T-Org-Reddragonit-BpmEngine-OnGatewayStarted'></a>
## OnGatewayStarted [#](#T-Org-Reddragonit-BpmEngine-OnGatewayStarted 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a process Gateway is starting

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| gateway | [T:Org.Reddragonit.BpmEngine.OnGatewayStarted](#T-T-Org-Reddragonit-BpmEngine-OnGatewayStarted 'T:Org.Reddragonit.BpmEngine.OnGatewayStarted') | The process Gateway that was started |

<a name='T-Org-Reddragonit-BpmEngine-OnMessageFlowCompleted'></a>
## OnMessageFlowCompleted [#](#T-Org-Reddragonit-BpmEngine-OnMessageFlowCompleted 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a Message Flow completed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| flow | [T:Org.Reddragonit.BpmEngine.OnMessageFlowCompleted](#T-T-Org-Reddragonit-BpmEngine-OnMessageFlowCompleted 'T:Org.Reddragonit.BpmEngine.OnMessageFlowCompleted') | The process Message Flow that completed |

<a name='T-Org-Reddragonit-BpmEngine-OnProcessCompleted'></a>
## OnProcessCompleted [#](#T-Org-Reddragonit-BpmEngine-OnProcessCompleted 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a Process is completed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| process | [T:Org.Reddragonit.BpmEngine.OnProcessCompleted](#T-T-Org-Reddragonit-BpmEngine-OnProcessCompleted 'T:Org.Reddragonit.BpmEngine.OnProcessCompleted') | The Process that completed |

<a name='T-Org-Reddragonit-BpmEngine-OnProcessError'></a>
## OnProcessError [#](#T-Org-Reddragonit-BpmEngine-OnProcessError 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a Process has an Error

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| process | [T:Org.Reddragonit.BpmEngine.OnProcessError](#T-T-Org-Reddragonit-BpmEngine-OnProcessError 'T:Org.Reddragonit.BpmEngine.OnProcessError') | The process that the error is contained in |

<a name='T-Org-Reddragonit-BpmEngine-OnProcessStarted'></a>
## OnProcessStarted [#](#T-Org-Reddragonit-BpmEngine-OnProcessStarted 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a Process is started

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| process | [T:Org.Reddragonit.BpmEngine.OnProcessStarted](#T-T-Org-Reddragonit-BpmEngine-OnProcessStarted 'T:Org.Reddragonit.BpmEngine.OnProcessStarted') | The Process being started |

<a name='T-Org-Reddragonit-BpmEngine-OnSequenceFlowCompleted'></a>
## OnSequenceFlowCompleted [#](#T-Org-Reddragonit-BpmEngine-OnSequenceFlowCompleted 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a Sequence Flow completes

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| flow | [T:Org.Reddragonit.BpmEngine.OnSequenceFlowCompleted](#T-T-Org-Reddragonit-BpmEngine-OnSequenceFlowCompleted 'T:Org.Reddragonit.BpmEngine.OnSequenceFlowCompleted') | The process Sequence Flow completed |

<a name='T-Org-Reddragonit-BpmEngine-OnStateChange'></a>
## OnStateChange [#](#T-Org-Reddragonit-BpmEngine-OnStateChange 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when the Process State changes

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stateDocument | [T:Org.Reddragonit.BpmEngine.OnStateChange](#T-T-Org-Reddragonit-BpmEngine-OnStateChange 'T:Org.Reddragonit.BpmEngine.OnStateChange') | The XML Document containing the Process State |

<a name='T-Org-Reddragonit-BpmEngine-OnSubProcessCompleted'></a>
## OnSubProcessCompleted [#](#T-Org-Reddragonit-BpmEngine-OnSubProcessCompleted 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a SubProcess is completed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| SubProcess | [T:Org.Reddragonit.BpmEngine.OnSubProcessCompleted](#T-T-Org-Reddragonit-BpmEngine-OnSubProcessCompleted 'T:Org.Reddragonit.BpmEngine.OnSubProcessCompleted') | The SubProcess that completed |

<a name='T-Org-Reddragonit-BpmEngine-OnSubProcessError'></a>
## OnSubProcessError [#](#T-Org-Reddragonit-BpmEngine-OnSubProcessError 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a SubProcess has an error

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| SubProcess | [T:Org.Reddragonit.BpmEngine.OnSubProcessError](#T-T-Org-Reddragonit-BpmEngine-OnSubProcessError 'T:Org.Reddragonit.BpmEngine.OnSubProcessError') | The SubProcess that had the error |

<a name='T-Org-Reddragonit-BpmEngine-OnSubProcessStarted'></a>
## OnSubProcessStarted [#](#T-Org-Reddragonit-BpmEngine-OnSubProcessStarted 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a SubProcess is starting

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| SubProcess | [T:Org.Reddragonit.BpmEngine.OnSubProcessStarted](#T-T-Org-Reddragonit-BpmEngine-OnSubProcessStarted 'T:Org.Reddragonit.BpmEngine.OnSubProcessStarted') | The SubProcess that started |

<a name='T-Org-Reddragonit-BpmEngine-OnTaskCompleted'></a>
## OnTaskCompleted [#](#T-Org-Reddragonit-BpmEngine-OnTaskCompleted 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a Task is completed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| task | [T:Org.Reddragonit.BpmEngine.OnTaskCompleted](#T-T-Org-Reddragonit-BpmEngine-OnTaskCompleted 'T:Org.Reddragonit.BpmEngine.OnTaskCompleted') | The process Task that completed |

<a name='T-Org-Reddragonit-BpmEngine-OnTaskError'></a>
## OnTaskError [#](#T-Org-Reddragonit-BpmEngine-OnTaskError 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a Task has an Error

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| task | [T:Org.Reddragonit.BpmEngine.OnTaskError](#T-T-Org-Reddragonit-BpmEngine-OnTaskError 'T:Org.Reddragonit.BpmEngine.OnTaskError') | The process Task having an error |

<a name='T-Org-Reddragonit-BpmEngine-OnTaskStarted'></a>
## OnTaskStarted [#](#T-Org-Reddragonit-BpmEngine-OnTaskStarted 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a Task is started

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| task | [T:Org.Reddragonit.BpmEngine.OnTaskStarted](#T-T-Org-Reddragonit-BpmEngine-OnTaskStarted 'T:Org.Reddragonit.BpmEngine.OnTaskStarted') | The process Task being started |
