##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This class is the primary class for the library. It implements a Business Process by constructing the object using a BPMN 2.0 compliant definition. This is followed by assigning delegates for handling the specific process events and then starting the process. A process can also be suspended and the suspended state loaded and resumed. It can also be cloned, including the current state and delegates in order to have more than once instance of the given process executing.

<a name='contents'></a>
  - [#ctor(doc)](#M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument- 'Org.Reddragonit.BpmEngine.BusinessProcess.#ctor(System.Xml.XmlDocument)')
  - [#ctor(doc,logLine)](#M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument,Org-Reddragonit-BpmEngine-LogLine- 'Org.Reddragonit.BpmEngine.BusinessProcess.#ctor(System.Xml.XmlDocument,Org.Reddragonit.BpmEngine.LogLine)')
  - [#ctor(doc,constants)](#M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument,Org-Reddragonit-BpmEngine-sProcessRuntimeConstant[]- 'Org.Reddragonit.BpmEngine.BusinessProcess.#ctor(System.Xml.XmlDocument,Org.Reddragonit.BpmEngine.sProcessRuntimeConstant[])')
  - [#ctor(doc,constants,logLine)](#M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument,Org-Reddragonit-BpmEngine-sProcessRuntimeConstant[],Org-Reddragonit-BpmEngine-LogLine- 'Org.Reddragonit.BpmEngine.BusinessProcess.#ctor(System.Xml.XmlDocument,Org.Reddragonit.BpmEngine.sProcessRuntimeConstant[],Org.Reddragonit.BpmEngine.LogLine)')
  - [#ctor(doc,stateLogLevel)](#M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument,Org-Reddragonit-BpmEngine-LogLevels- 'Org.Reddragonit.BpmEngine.BusinessProcess.#ctor(System.Xml.XmlDocument,Org.Reddragonit.BpmEngine.LogLevels)')
  - [#ctor(doc,stateLogLevel,logLine)](#M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument,Org-Reddragonit-BpmEngine-LogLevels,Org-Reddragonit-BpmEngine-LogLine- 'Org.Reddragonit.BpmEngine.BusinessProcess.#ctor(System.Xml.XmlDocument,Org.Reddragonit.BpmEngine.LogLevels,Org.Reddragonit.BpmEngine.LogLine)')
  - [#ctor(doc,stateLogLevel,constants)](#M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument,Org-Reddragonit-BpmEngine-LogLevels,Org-Reddragonit-BpmEngine-sProcessRuntimeConstant[]- 'Org.Reddragonit.BpmEngine.BusinessProcess.#ctor(System.Xml.XmlDocument,Org.Reddragonit.BpmEngine.LogLevels,Org.Reddragonit.BpmEngine.sProcessRuntimeConstant[])')
  - [#ctor(doc,stateLogLevel,constants,logLine)](#M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument,Org-Reddragonit-BpmEngine-LogLevels,Org-Reddragonit-BpmEngine-sProcessRuntimeConstant[],Org-Reddragonit-BpmEngine-LogLine- 'Org.Reddragonit.BpmEngine.BusinessProcess.#ctor(System.Xml.XmlDocument,Org.Reddragonit.BpmEngine.LogLevels,Org.Reddragonit.BpmEngine.sProcessRuntimeConstant[],Org.Reddragonit.BpmEngine.LogLine)')
  - [BeginManualTask](#P-Org-Reddragonit-BpmEngine-BusinessProcess-BeginManualTask 'Org.Reddragonit.BpmEngine.BusinessProcess.BeginManualTask')
  - [BeginUserTask](#P-Org-Reddragonit-BpmEngine-BusinessProcess-BeginUserTask 'Org.Reddragonit.BpmEngine.BusinessProcess.BeginUserTask')
  - [Current](#P-Org-Reddragonit-BpmEngine-BusinessProcess-Current 'Org.Reddragonit.BpmEngine.BusinessProcess.Current')
  - [Document](#P-Org-Reddragonit-BpmEngine-BusinessProcess-Document 'Org.Reddragonit.BpmEngine.BusinessProcess.Document')
  - [IsEventStartValid](#P-Org-Reddragonit-BpmEngine-BusinessProcess-IsEventStartValid 'Org.Reddragonit.BpmEngine.BusinessProcess.IsEventStartValid')
  - [IsFlowValid](#P-Org-Reddragonit-BpmEngine-BusinessProcess-IsFlowValid 'Org.Reddragonit.BpmEngine.BusinessProcess.IsFlowValid')
  - [IsProcessStartValid](#P-Org-Reddragonit-BpmEngine-BusinessProcess-IsProcessStartValid 'Org.Reddragonit.BpmEngine.BusinessProcess.IsProcessStartValid')
  - [Item](#P-Org-Reddragonit-BpmEngine-BusinessProcess-Item-System-String- 'Org.Reddragonit.BpmEngine.BusinessProcess.Item(System.String)')
  - [Keys](#P-Org-Reddragonit-BpmEngine-BusinessProcess-Keys 'Org.Reddragonit.BpmEngine.BusinessProcess.Keys')
  - [LogException](#P-Org-Reddragonit-BpmEngine-BusinessProcess-LogException 'Org.Reddragonit.BpmEngine.BusinessProcess.LogException')
  - [LogLine](#P-Org-Reddragonit-BpmEngine-BusinessProcess-LogLine 'Org.Reddragonit.BpmEngine.BusinessProcess.LogLine')
  - [OnEventCompleted](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnEventCompleted 'Org.Reddragonit.BpmEngine.BusinessProcess.OnEventCompleted')
  - [OnEventError](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnEventError 'Org.Reddragonit.BpmEngine.BusinessProcess.OnEventError')
  - [OnEventStarted](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnEventStarted 'Org.Reddragonit.BpmEngine.BusinessProcess.OnEventStarted')
  - [OnGatewayCompleted](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnGatewayCompleted 'Org.Reddragonit.BpmEngine.BusinessProcess.OnGatewayCompleted')
  - [OnGatewayError](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnGatewayError 'Org.Reddragonit.BpmEngine.BusinessProcess.OnGatewayError')
  - [OnGatewayStarted](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnGatewayStarted 'Org.Reddragonit.BpmEngine.BusinessProcess.OnGatewayStarted')
  - [OnMessageFlowCompleted](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnMessageFlowCompleted 'Org.Reddragonit.BpmEngine.BusinessProcess.OnMessageFlowCompleted')
  - [OnProcessCompleted](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnProcessCompleted 'Org.Reddragonit.BpmEngine.BusinessProcess.OnProcessCompleted')
  - [OnProcessError](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnProcessError 'Org.Reddragonit.BpmEngine.BusinessProcess.OnProcessError')
  - [OnProcessStarted](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnProcessStarted 'Org.Reddragonit.BpmEngine.BusinessProcess.OnProcessStarted')
  - [OnSequenceFlowCompleted](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnSequenceFlowCompleted 'Org.Reddragonit.BpmEngine.BusinessProcess.OnSequenceFlowCompleted')
  - [OnStateChange](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnStateChange 'Org.Reddragonit.BpmEngine.BusinessProcess.OnStateChange')
  - [OnSubProcessCompleted](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnSubProcessCompleted 'Org.Reddragonit.BpmEngine.BusinessProcess.OnSubProcessCompleted')
  - [OnSubProcessError](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnSubProcessError 'Org.Reddragonit.BpmEngine.BusinessProcess.OnSubProcessError')
  - [OnSubProcessStarted](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnSubProcessStarted 'Org.Reddragonit.BpmEngine.BusinessProcess.OnSubProcessStarted')
  - [OnTaskCompleted](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnTaskCompleted 'Org.Reddragonit.BpmEngine.BusinessProcess.OnTaskCompleted')
  - [OnTaskError](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnTaskError 'Org.Reddragonit.BpmEngine.BusinessProcess.OnTaskError')
  - [OnTaskStarted](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnTaskStarted 'Org.Reddragonit.BpmEngine.BusinessProcess.OnTaskStarted')
  - [ProcessBusinessRuleTask](#P-Org-Reddragonit-BpmEngine-BusinessProcess-ProcessBusinessRuleTask 'Org.Reddragonit.BpmEngine.BusinessProcess.ProcessBusinessRuleTask')
  - [ProcessRecieveTask](#P-Org-Reddragonit-BpmEngine-BusinessProcess-ProcessRecieveTask 'Org.Reddragonit.BpmEngine.BusinessProcess.ProcessRecieveTask')
  - [ProcessScriptTask](#P-Org-Reddragonit-BpmEngine-BusinessProcess-ProcessScriptTask 'Org.Reddragonit.BpmEngine.BusinessProcess.ProcessScriptTask')
  - [ProcessSendTask](#P-Org-Reddragonit-BpmEngine-BusinessProcess-ProcessSendTask 'Org.Reddragonit.BpmEngine.BusinessProcess.ProcessSendTask')
  - [ProcessServiceTask](#P-Org-Reddragonit-BpmEngine-BusinessProcess-ProcessServiceTask 'Org.Reddragonit.BpmEngine.BusinessProcess.ProcessServiceTask')
  - [ProcessTask](#P-Org-Reddragonit-BpmEngine-BusinessProcess-ProcessTask 'Org.Reddragonit.BpmEngine.BusinessProcess.ProcessTask')
  - [State](#P-Org-Reddragonit-BpmEngine-BusinessProcess-State 'Org.Reddragonit.BpmEngine.BusinessProcess.State')
  - [StateLogLevel](#P-Org-Reddragonit-BpmEngine-BusinessProcess-StateLogLevel 'Org.Reddragonit.BpmEngine.BusinessProcess.StateLogLevel')
  - [Animate(outputVariables)](#M-Org-Reddragonit-BpmEngine-BusinessProcess-Animate-System-Boolean- 'Org.Reddragonit.BpmEngine.BusinessProcess.Animate(System.Boolean)')
  - [BeginProcess(variables)](#M-Org-Reddragonit-BpmEngine-BusinessProcess-BeginProcess-Org-Reddragonit-BpmEngine-ProcessVariablesContainer- 'Org.Reddragonit.BpmEngine.BusinessProcess.BeginProcess(Org.Reddragonit.BpmEngine.ProcessVariablesContainer)')
  - [Clone(includeState,includeDelegates)](#M-Org-Reddragonit-BpmEngine-BusinessProcess-Clone-System-Boolean,System-Boolean- 'Org.Reddragonit.BpmEngine.BusinessProcess.Clone(System.Boolean,System.Boolean)')
  - [Diagram(outputVariables)](#M-Org-Reddragonit-BpmEngine-BusinessProcess-Diagram-System-Boolean- 'Org.Reddragonit.BpmEngine.BusinessProcess.Diagram(System.Boolean)')
  - [LoadState(doc)](#M-Org-Reddragonit-BpmEngine-BusinessProcess-LoadState-System-Xml-XmlDocument- 'Org.Reddragonit.BpmEngine.BusinessProcess.LoadState(System.Xml.XmlDocument)')
  - [LoadState(doc,autoResume)](#M-Org-Reddragonit-BpmEngine-BusinessProcess-LoadState-System-Xml-XmlDocument,System-Boolean- 'Org.Reddragonit.BpmEngine.BusinessProcess.LoadState(System.Xml.XmlDocument,System.Boolean)')
  - [Resume()](#M-Org-Reddragonit-BpmEngine-BusinessProcess-Resume 'Org.Reddragonit.BpmEngine.BusinessProcess.Resume')
  - [Suspend()](#M-Org-Reddragonit-BpmEngine-BusinessProcess-Suspend 'Org.Reddragonit.BpmEngine.BusinessProcess.Suspend')
  - [WaitForCompletion()](#M-Org-Reddragonit-BpmEngine-BusinessProcess-WaitForCompletion 'Org.Reddragonit.BpmEngine.BusinessProcess.WaitForCompletion')
  - [WaitForCompletion(millisecondsTimeout)](#M-Org-Reddragonit-BpmEngine-BusinessProcess-WaitForCompletion-System-Int32- 'Org.Reddragonit.BpmEngine.BusinessProcess.WaitForCompletion(System.Int32)')
  - [WaitForCompletion(timeout)](#M-Org-Reddragonit-BpmEngine-BusinessProcess-WaitForCompletion-System-TimeSpan- 'Org.Reddragonit.BpmEngine.BusinessProcess.WaitForCompletion(System.TimeSpan)')
  - [WaitForCompletion(millisecondsTimeout,exitContext)](#M-Org-Reddragonit-BpmEngine-BusinessProcess-WaitForCompletion-System-Int32,System-Boolean- 'Org.Reddragonit.BpmEngine.BusinessProcess.WaitForCompletion(System.Int32,System.Boolean)')
  - [WaitForCompletion(timeout,exitContext)](#M-Org-Reddragonit-BpmEngine-BusinessProcess-WaitForCompletion-System-TimeSpan,System-Boolean- 

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument-'></a>
### #ctor(doc) `constructor` [#](#M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a new instance of the BusinessProcess passing it the definition only

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| doc | [System.Xml.XmlDocument](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Xml.XmlDocument 'System.Xml.XmlDocument') | The Xml Document containing the BPMN 2.0 definition |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument,Org-Reddragonit-BpmEngine-LogLine-'></a>
### #ctor(doc,logLine) `constructor` [#](#M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument,Org-Reddragonit-BpmEngine-LogLine- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a new instance of the BusinessProcess passing it the definition and LogLine delegate

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| doc | [System.Xml.XmlDocument](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Xml.XmlDocument 'System.Xml.XmlDocument') | The Xml Document containing the BPMN 2.0 definition |
| logLine | [Org.Reddragonit.BpmEngine.LogLine](#T-Org-Reddragonit-BpmEngine-LogLine 'Org.Reddragonit.BpmEngine.LogLine') | The LogLine delegate |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument,Org-Reddragonit-BpmEngine-sProcessRuntimeConstant[]-'></a>
### #ctor(doc,constants) `constructor` [#](#M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument,Org-Reddragonit-BpmEngine-sProcessRuntimeConstant[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a new instance of the BusinessProcess passing it the definition and runtime constants

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| doc | [System.Xml.XmlDocument](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Xml.XmlDocument 'System.Xml.XmlDocument') | The Xml Document containing the BPMN 2.0 definition |
| constants | [Org.Reddragonit.BpmEngine.sProcessRuntimeConstant[]](#T-Org-Reddragonit-BpmEngine-sProcessRuntimeConstant[] 'Org.Reddragonit.BpmEngine.sProcessRuntimeConstant[]') | An array of runtime constants that are set for this particular instance of the process |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument,Org-Reddragonit-BpmEngine-sProcessRuntimeConstant[],Org-Reddragonit-BpmEngine-LogLine-'></a>
### #ctor(doc,constants,logLine) `constructor` [#](#M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument,Org-Reddragonit-BpmEngine-sProcessRuntimeConstant[],Org-Reddragonit-BpmEngine-LogLine- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a new instance of the BusinessProcess passing it the definition, runtime constants and the LogLine delegate

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| doc | [System.Xml.XmlDocument](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Xml.XmlDocument 'System.Xml.XmlDocument') | The Xml Document containing the BPMN 2.0 definition |
| constants | [Org.Reddragonit.BpmEngine.sProcessRuntimeConstant[]](#T-Org-Reddragonit-BpmEngine-sProcessRuntimeConstant[] 'Org.Reddragonit.BpmEngine.sProcessRuntimeConstant[]') | An array of runtime constants that are set for this particular instance of the process |
| logLine | [Org.Reddragonit.BpmEngine.LogLine](#T-Org-Reddragonit-BpmEngine-LogLine 'Org.Reddragonit.BpmEngine.LogLine') | The LogLine delegate |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument,Org-Reddragonit-BpmEngine-LogLevels-'></a>
### #ctor(doc,stateLogLevel) `constructor` [#](#M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument,Org-Reddragonit-BpmEngine-LogLevels- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a new instance of the BusinessProcess passing it the definition and StateLogLevel

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| doc | [System.Xml.XmlDocument](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Xml.XmlDocument 'System.Xml.XmlDocument') | The Xml Document containing the BPMN 2.0 definition |
| stateLogLevel | [Org.Reddragonit.BpmEngine.LogLevels](#T-Org-Reddragonit-BpmEngine-LogLevels 'Org.Reddragonit.BpmEngine.LogLevels') | The log level to use for logging data into the process state |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument,Org-Reddragonit-BpmEngine-LogLevels,Org-Reddragonit-BpmEngine-LogLine-'></a>
### #ctor(doc,stateLogLevel,logLine) `constructor` [#](#M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument,Org-Reddragonit-BpmEngine-LogLevels,Org-Reddragonit-BpmEngine-LogLine- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a new instance of the BusinessProcess passing it the definition, the StateLogLevel and the LogLine delegate

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| doc | [System.Xml.XmlDocument](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Xml.XmlDocument 'System.Xml.XmlDocument') | The Xml Document containing the BPMN 2.0 definition |
| stateLogLevel | [Org.Reddragonit.BpmEngine.LogLevels](#T-Org-Reddragonit-BpmEngine-LogLevels 'Org.Reddragonit.BpmEngine.LogLevels') | The log level to use for logging data into the process state |
| logLine | [Org.Reddragonit.BpmEngine.LogLine](#T-Org-Reddragonit-BpmEngine-LogLine 'Org.Reddragonit.BpmEngine.LogLine') | The LogLine delegate |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument,Org-Reddragonit-BpmEngine-LogLevels,Org-Reddragonit-BpmEngine-sProcessRuntimeConstant[]-'></a>
### #ctor(doc,stateLogLevel,constants) `constructor` [#](#M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument,Org-Reddragonit-BpmEngine-LogLevels,Org-Reddragonit-BpmEngine-sProcessRuntimeConstant[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a new instance of the BusinessProcess passing it the definition, the StateLogLevel and runtime constants

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| doc | [System.Xml.XmlDocument](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Xml.XmlDocument 'System.Xml.XmlDocument') | The Xml Document containing the BPMN 2.0 definition |
| stateLogLevel | [Org.Reddragonit.BpmEngine.LogLevels](#T-Org-Reddragonit-BpmEngine-LogLevels 'Org.Reddragonit.BpmEngine.LogLevels') | The log level to use for logging data into the process state |
| constants | [Org.Reddragonit.BpmEngine.sProcessRuntimeConstant[]](#T-Org-Reddragonit-BpmEngine-sProcessRuntimeConstant[] 'Org.Reddragonit.BpmEngine.sProcessRuntimeConstant[]') | An array of runtime constants that are set for this particular instance of the process |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument,Org-Reddragonit-BpmEngine-LogLevels,Org-Reddragonit-BpmEngine-sProcessRuntimeConstant[],Org-Reddragonit-BpmEngine-LogLine-'></a>
### #ctor(doc,stateLogLevel,constants,logLine) `constructor` [#](#M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument,Org-Reddragonit-BpmEngine-LogLevels,Org-Reddragonit-BpmEngine-sProcessRuntimeConstant[],Org-Reddragonit-BpmEngine-LogLine- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a new instance of the BusinessProcess passing it the definition, StateLogLevel, runtime constants and LogLine delegate

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| doc | [System.Xml.XmlDocument](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Xml.XmlDocument 'System.Xml.XmlDocument') | The Xml Document containing the BPMN 2.0 definition |
| stateLogLevel | [Org.Reddragonit.BpmEngine.LogLevels](#T-Org-Reddragonit-BpmEngine-LogLevels 'Org.Reddragonit.BpmEngine.LogLevels') | The log level to use for logging data into the process state |
| constants | [Org.Reddragonit.BpmEngine.sProcessRuntimeConstant[]](#T-Org-Reddragonit-BpmEngine-sProcessRuntimeConstant[] 'Org.Reddragonit.BpmEngine.sProcessRuntimeConstant[]') | An array of runtime constants that are set for this particular instance of the process |
| logLine | [Org.Reddragonit.BpmEngine.LogLine](#T-Org-Reddragonit-BpmEngine-LogLine 'Org.Reddragonit.BpmEngine.LogLine') | The LogLine delegate |

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-BeginManualTask'></a>
### BeginManualTask `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-BeginManualTask 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the Begin Manual Task delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-BeginUserTask'></a>
### BeginUserTask `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-BeginUserTask 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the Begin User Task delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-Current'></a>
### Current `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-Current 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The current Business Process inside the current thread

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-Document'></a>
### Document `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-Document 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The XML Document that was supplied to the constructor containing the BPMN 2.0 definition

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-IsEventStartValid'></a>
### IsEventStartValid `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-IsEventStartValid 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the Is Event Start Valid delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-IsFlowValid'></a>
### IsFlowValid `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-IsFlowValid 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the Is Flow Valid delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-IsProcessStartValid'></a>
### IsProcessStartValid `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-IsProcessStartValid 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the Is Process Start Valid delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-Item-System-String-'></a>
### Item `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-Item-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

This is used to access the values of the process runtime and definition constants

##### Returns

The value of the variable

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the variable |

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-Keys'></a>
### Keys `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-Keys 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Called to obtain the names of all process runtime and definition constants

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-LogException'></a>
### LogException `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-LogException 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the Log Exception delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-LogLine'></a>
### LogLine `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-LogLine 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the Log Line delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnEventCompleted'></a>
### OnEventCompleted `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnEventCompleted 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the Event Completed delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnEventError'></a>
### OnEventError `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnEventError 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the Event Error delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnEventStarted'></a>
### OnEventStarted `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnEventStarted 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the Event Started delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnGatewayCompleted'></a>
### OnGatewayCompleted `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnGatewayCompleted 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the Gateway Completed delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnGatewayError'></a>
### OnGatewayError `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnGatewayError 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the Gateway Error delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnGatewayStarted'></a>
### OnGatewayStarted `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnGatewayStarted 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the Gateway Started delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnMessageFlowCompleted'></a>
### OnMessageFlowCompleted `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnMessageFlowCompleted 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the Message Flow Complete delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnProcessCompleted'></a>
### OnProcessCompleted `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnProcessCompleted 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the Process Completed delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnProcessError'></a>
### OnProcessError `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnProcessError 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the Process Error delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnProcessStarted'></a>
### OnProcessStarted `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnProcessStarted 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the Process Started delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnSequenceFlowCompleted'></a>
### OnSequenceFlowCompleted `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnSequenceFlowCompleted 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the Sequence Flow Complete delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnStateChange'></a>
### OnStateChange `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnStateChange 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the State Change delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnSubProcessCompleted'></a>
### OnSubProcessCompleted `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnSubProcessCompleted 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the Sub Process Completed delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnSubProcessError'></a>
### OnSubProcessError `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnSubProcessError 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the Sub Process Error delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnSubProcessStarted'></a>
### OnSubProcessStarted `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnSubProcessStarted 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the Sub Process Started delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnTaskCompleted'></a>
### OnTaskCompleted `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnTaskCompleted 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the Task Completed delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnTaskError'></a>
### OnTaskError `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnTaskError 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the Task Error delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnTaskStarted'></a>
### OnTaskStarted `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-OnTaskStarted 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the Task Started delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-ProcessBusinessRuleTask'></a>
### ProcessBusinessRuleTask `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-ProcessBusinessRuleTask 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the Process Business Rule Task delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-ProcessRecieveTask'></a>
### ProcessRecieveTask `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-ProcessRecieveTask 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the Process Recieve Task delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-ProcessScriptTask'></a>
### ProcessScriptTask `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-ProcessScriptTask 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the Process Script Task delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-ProcessSendTask'></a>
### ProcessSendTask `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-ProcessSendTask 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the Process Send Task delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-ProcessServiceTask'></a>
### ProcessServiceTask `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-ProcessServiceTask 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the Process Service Task delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-ProcessTask'></a>
### ProcessTask `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-ProcessTask 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to define the Process Task delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-State'></a>
### State `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-State 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The Process State of the current process

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-StateLogLevel'></a>
### StateLogLevel `property` [#](#P-Org-Reddragonit-BpmEngine-BusinessProcess-StateLogLevel 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The log level to use inside the state document for logging

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-Animate-System-Boolean-'></a>
### Animate(outputVariables) `method` [#](#M-Org-Reddragonit-BpmEngine-BusinessProcess-Animate-System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Called to render an animated version of the process (output in GIF format). This will animate each step of the process using the current state.

##### Returns

a binary array of data containing the animated GIF

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| outputVariables | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Set true to output the variables into the diagram |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-BeginProcess-Org-Reddragonit-BpmEngine-ProcessVariablesContainer-'></a>
### BeginProcess(variables) `method` [#](#M-Org-Reddragonit-BpmEngine-BusinessProcess-BeginProcess-Org-Reddragonit-BpmEngine-ProcessVariablesContainer- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Called to start this instance of the defined BusinessProcess

##### Returns

true if the process was successfully started

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| variables | [Org.Reddragonit.BpmEngine.ProcessVariablesContainer](#T-Org-Reddragonit-BpmEngine-ProcessVariablesContainer 'Org.Reddragonit.BpmEngine.ProcessVariablesContainer') | The variables to start the process with |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-Clone-System-Boolean,System-Boolean-'></a>
### Clone(includeState,includeDelegates) `method` [#](#M-Org-Reddragonit-BpmEngine-BusinessProcess-Clone-System-Boolean,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Called to clone a new instance of the process. This would be used for efficincy when executing multiple instances since this will have already read and loaded the definition.

##### Returns

A new instance of the current BusinessProcess with the process defintion already loaded

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| includeState | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Set true to include the current process state |
| includeDelegates | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Set true to include all the delegates |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-Diagram-System-Boolean-'></a>
### Diagram(outputVariables) `method` [#](#M-Org-Reddragonit-BpmEngine-BusinessProcess-Diagram-System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Called to render a PNG image of the process at its current state

##### Returns

A Bitmap containing a rendered image of the process at its current state

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| outputVariables | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Set true to include outputting variables into the image |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-LoadState-System-Xml-XmlDocument-'></a>
### LoadState(doc) `method` [#](#M-Org-Reddragonit-BpmEngine-BusinessProcess-LoadState-System-Xml-XmlDocument- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Called to load the process state from an XmlDocument

##### Returns

true if succeeded or false if failed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| doc | [System.Xml.XmlDocument](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Xml.XmlDocument 'System.Xml.XmlDocument') | The process state document |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-LoadState-System-Xml-XmlDocument,System-Boolean-'></a>
### LoadState(doc,autoResume) `method` [#](#M-Org-Reddragonit-BpmEngine-BusinessProcess-LoadState-System-Xml-XmlDocument,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Called to load the process state from an XmlDocument

##### Returns

true if successed or false if failed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| doc | [System.Xml.XmlDocument](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Xml.XmlDocument 'System.Xml.XmlDocument') | The process state document |
| autoResume | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | set true if the process was suspended and needs to resume once loaded |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-Resume'></a>
### Resume() `method` [#](#M-Org-Reddragonit-BpmEngine-BusinessProcess-Resume 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Called to Resume a suspended process. Will fail if the process is not currently suspended.

##### Parameters

This method has no parameters.

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-Suspend'></a>
### Suspend() `method` [#](#M-Org-Reddragonit-BpmEngine-BusinessProcess-Suspend 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Called to suspend a running process

##### Parameters

This method has no parameters.

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-WaitForCompletion'></a>
### WaitForCompletion() `method` [#](#M-Org-Reddragonit-BpmEngine-BusinessProcess-WaitForCompletion 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to lock a Thread into waiting for the process to complete

##### Returns

the result of calling WaitOne on the Process Complete manual reset event

##### Parameters

This method has no parameters.

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-WaitForCompletion-System-Int32-'></a>
### WaitForCompletion(millisecondsTimeout) `method` [#](#M-Org-Reddragonit-BpmEngine-BusinessProcess-WaitForCompletion-System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to lock a Thread into waiting for the process to complete including a timeout

##### Returns

the result of calling WaitOne(millisecondsTimeout) on the Process Complete manual reset event

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| millisecondsTimeout | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The timeout for the process to complete |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-WaitForCompletion-System-TimeSpan-'></a>
### WaitForCompletion(timeout) `method` [#](#M-Org-Reddragonit-BpmEngine-BusinessProcess-WaitForCompletion-System-TimeSpan- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to lock a Thread into waiting for the process to complete including a timeout

##### Returns

the result of calling WaitOne(timeout) on the Process Complete manual reset event

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| timeout | [System.TimeSpan](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeSpan 'System.TimeSpan') | The timeout for the process to complete |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-WaitForCompletion-System-Int32,System-Boolean-'></a>
### WaitForCompletion(millisecondsTimeout,exitContext) `method` [#](#M-Org-Reddragonit-BpmEngine-BusinessProcess-WaitForCompletion-System-Int32,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to lock a Thread into waiting for the process to complete including a timeout and exit context

##### Returns

the result of calling WaitOne(millisecondsTimeout,exitContext) on the Process Complete manual reset event

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| millisecondsTimeout | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The timeout for the process to complete |
| exitContext | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | The exitContext variable |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-WaitForCompletion-System-TimeSpan,System-Boolean-'></a>
### WaitForCompletion(timeout,exitContext) `method` [#](#M-Org-Reddragonit-BpmEngine-BusinessProcess-WaitForCompletion-System-TimeSpan,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to lock a Thread into waiting for the process to complete including a timeout and exit context

##### Returns

the result of calling WaitOne(timeout,exitContext) on the Process Complete manual reset event

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| timeout | [System.TimeSpan](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeSpan 'System.TimeSpan') | The timeout for the process to complete |
| exitContext | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | The exitContext variable |
