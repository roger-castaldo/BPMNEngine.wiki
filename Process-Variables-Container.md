<a name='contents'></a>
##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This implements a container to house the process variables and allows for editing of those variables.

- [#ctor()](#M-Org-Reddragonit-BpmEngine-ProcessVariablesContainer-#ctor 'Org.Reddragonit.BpmEngine.ProcessVariablesContainer.#ctor')
  - [FullKeys](#P-Org-Reddragonit-BpmEngine-ProcessVariablesContainer-FullKeys 'Org.Reddragonit.BpmEngine.ProcessVariablesContainer.FullKeys')
  - [Item](#P-Org-Reddragonit-BpmEngine-ProcessVariablesContainer-Item-System-String- 'Org.Reddragonit.BpmEngine.ProcessVariablesContainer.Item(System.String)')
  - [Keys](#P-Org-Reddragonit-BpmEngine-ProcessVariablesContainer-Keys 'Org.Reddragonit.BpmEngine.ProcessVariablesContainer.Keys')

<a name='M-Org-Reddragonit-BpmEngine-ProcessVariablesContainer-#ctor'></a>
### #ctor() `constructor` [#](#M-Org-Reddragonit-BpmEngine-ProcessVariablesContainer-#ctor 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a new empty instance of container to house variables

##### Parameters

This constructor has no parameters.

<a name='P-Org-Reddragonit-BpmEngine-ProcessVariablesContainer-FullKeys'></a>
### FullKeys `property` [#](#P-Org-Reddragonit-BpmEngine-ProcessVariablesContainer-FullKeys 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Called to get a list of all process variable names available, including process definition constants and runtime constants

<a name='P-Org-Reddragonit-BpmEngine-ProcessVariablesContainer-Item-System-String-'></a>
### Item `property` [#](#P-Org-Reddragonit-BpmEngine-ProcessVariablesContainer-Item-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Called to get or set the value of a process variable

##### Returns

The value of the process variable or null if not found

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the process variable |

<a name='P-Org-Reddragonit-BpmEngine-ProcessVariablesContainer-Keys'></a>
### Keys `property` [#](#P-Org-Reddragonit-BpmEngine-ProcessVariablesContainer-Keys 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Called to get a list of all process variable names available



