<a name='contents'></a>
##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This class implements a Read Only version of the process variables container. These are using in event delegates as the process variables cannot be changed by events.

  - [Error](#P-Org-Reddragonit-BpmEngine-ReadOnlyProcessVariablesContainer-Error 'Org.Reddragonit.BpmEngine.ReadOnlyProcessVariablesContainer.Error')
  - [FullKeys](#P-Org-Reddragonit-BpmEngine-ReadOnlyProcessVariablesContainer-FullKeys 'Org.Reddragonit.BpmEngine.ReadOnlyProcessVariablesContainer.FullKeys')
  - [Item](#P-Org-Reddragonit-BpmEngine-ReadOnlyProcessVariablesContainer-Item-System-String- 'Org.Reddragonit.BpmEngine.ReadOnlyProcessVariablesContainer.Item(System.String)')
  - [Keys](#P-Org-Reddragonit-BpmEngine-ReadOnlyProcessVariablesContainer-Keys 'Org.Reddragonit.BpmEngine.ReadOnlyProcessVariablesContainer.Keys')

<a name='P-Org-Reddragonit-BpmEngine-ReadOnlyProcessVariablesContainer-Error'></a>
### Error `property` [#](#P-Org-Reddragonit-BpmEngine-ReadOnlyProcessVariablesContainer-Error 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The error that occured, assuming this was passed to an error event delgate this will have a value

<a name='P-Org-Reddragonit-BpmEngine-ReadOnlyProcessVariablesContainer-FullKeys'></a>
### FullKeys `property` [#](#P-Org-Reddragonit-BpmEngine-ReadOnlyProcessVariablesContainer-FullKeys 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Called to get a list of all process variable names available, including process definition constants and runtime constants

<a name='P-Org-Reddragonit-BpmEngine-ReadOnlyProcessVariablesContainer-Item-System-String-'></a>
### Item `property` [#](#P-Org-Reddragonit-BpmEngine-ReadOnlyProcessVariablesContainer-Item-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Called to get the value of a process variable

##### Returns

The value of the variable or null if not found

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the process variable |

<a name='P-Org-Reddragonit-BpmEngine-ReadOnlyProcessVariablesContainer-Keys'></a>
### Keys `property` [#](#P-Org-Reddragonit-BpmEngine-ReadOnlyProcessVariablesContainer-Keys 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Called to get a list of all process variable names available
