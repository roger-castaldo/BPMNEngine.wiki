Welcome to BPMEngine a library designed to execute BPMN 2.0 compliant diagrams (XML Documents) and execute them in software.  The execution of a business process can be extended by creating xml elements inside of the bpmn:extensionElements item inside BPMN (which is the compliant method).  When executing a process and intercepting the tasks and elements, you can write code to access the elements inside of the item to perform appropriate steps based on the extension that has been written.

## Contents
- [BusinessProcess](#Org-Reddragonit-BpmEngine-BusinessProcess- 'Org.Reddragonit.BpmEngine.BusinessProcess')
  - [#ctor(doc,constants,logLine,logException,onEventStarted,onEventCompleted,onEventError,onTaskStarted,onTaskCompleted,onTaskError,onProcessStarted,onProcessCompleted,onProcessError,onSequenceFlowCompleted,onMessageFlowCompleted,onGatewayStarted,onGatewayCompleted,onGatewayError,onSubProcessStarted,onSubProcessCompleted,onSubProcessError,onStateChange,onElementAborted,isEventStartValid,isProcessStartValid,isFlowValid,processBusinessRuleTask,beginManualTask,processRecieveTask,processScriptTask,processSendTask,processServiceTask,processTask,beginUserTask)](#Org-Reddragonit-BpmEngine-BusinessProcess-2 'Org.Reddragonit.BpmEngine.BusinessProcess.#ctor(doc,constants,logLine,logException,onEventStarted,onEventCompleted,onEventError,onTaskStarted,onTaskCompleted,onTaskError,onProcessStarted,onProcessCompleted,onProcessError,onSequenceFlowCompleted,onMessageFlowCompleted,onGatewayStarted,onGatewayCompleted,onGatewayError,onSubProcessStarted,onSubProcessCompleted,onSubProcessError,onStateChange,onElementAborted,isEventStartValid,isProcessStartValid,isFlowValid,processBusinessRuleTask,beginManualTask,processRecieveTask,processScriptTask,processSendTask,processServiceTask,processTask,beginUserTask)')
  - [Document](#Org-Reddragonit-BpmEngine-BusinessProcess-0 'Org.Reddragonit.BpmEngine.BusinessProcess.Document')
  - [Item](#Org-Reddragonit-BpmEngine-BusinessProcess-1 'Org.Reddragonit.BpmEngine.BusinessProcess.Item')
  - [LoadState(doc,autoResume,logLine,logException,onEventStarted,onEventCompleted,onEventError,onTaskStarted,onTaskCompleted,onTaskError,onProcessStarted,onProcessCompleted,onProcessError,onSequenceFlowCompleted,onMessageFlowCompleted,onGatewayStarted,onGatewayCompleted,onGatewayError,onSubProcessStarted,onSubProcessCompleted,onSubProcessError,onStateChange,onElementAborted,isEventStartValid,isProcessStartValid,isFlowValid,processBusinessRuleTask,beginManualTask,processRecieveTask,processScriptTask,processSendTask,processServiceTask,processTask,beginUserTask,stateLogLevel)](#Org-Reddragonit-BpmEngine-BusinessProcess-3 'Org.Reddragonit.BpmEngine.BusinessProcess.LoadState(doc,autoResume,logLine,logException,onEventStarted,onEventCompleted,onEventError,onTaskStarted,onTaskCompleted,onTaskError,onProcessStarted,onProcessCompleted,onProcessError,onSequenceFlowCompleted,onMessageFlowCompleted,onGatewayStarted,onGatewayCompleted,onGatewayError,onSubProcessStarted,onSubProcessCompleted,onSubProcessError,onStateChange,onElementAborted,isEventStartValid,isProcessStartValid,isFlowValid,processBusinessRuleTask,beginManualTask,processRecieveTask,processScriptTask,processSendTask,processServiceTask,processTask,beginUserTask,stateLogLevel)')
  - [Diagram(type)](#Org-Reddragonit-BpmEngine-BusinessProcess-4 'Org.Reddragonit.BpmEngine.BusinessProcess.Diagram(type)')
  - [BeginProcess(pars,logLine,logException,onEventStarted,onEventCompleted,onEventError,onTaskStarted,onTaskCompleted,onTaskError,onProcessStarted,onProcessCompleted,onProcessError,onSequenceFlowCompleted,onMessageFlowCompleted,onGatewayStarted,onGatewayCompleted,onGatewayError,onSubProcessStarted,onSubProcessCompleted,onSubProcessError,onStateChange,onElementAborted,isEventStartValid,isProcessStartValid,isFlowValid,processBusinessRuleTask,beginManualTask,processRecieveTask,processScriptTask,processSendTask,processServiceTask,processTask,beginUserTask,stateLogLevel,)](#Org-Reddragonit-BpmEngine-BusinessProcess-5 'Org.Reddragonit.BpmEngine.BusinessProcess.BeginProcess(pars,logLine,logException,onEventStarted,onEventCompleted,onEventError,onTaskStarted,onTaskCompleted,onTaskError,onProcessStarted,onProcessCompleted,onProcessError,onSequenceFlowCompleted,onMessageFlowCompleted,onGatewayStarted,onGatewayCompleted,onGatewayError,onSubProcessStarted,onSubProcessCompleted,onSubProcessError,onStateChange,onElementAborted,isEventStartValid,isProcessStartValid,isFlowValid,processBusinessRuleTask,beginManualTask,processRecieveTask,processScriptTask,processSendTask,processServiceTask,processTask,beginUserTask,stateLogLevel,)')
  - [Dispose](#Org-Reddragonit-BpmEngine-BusinessProcess-6 'Org.Reddragonit.BpmEngine.BusinessProcess.Dispose')
  - [Equals(obj)](#Org-Reddragonit-BpmEngine-BusinessProcess-7 'Org.Reddragonit.BpmEngine.BusinessProcess.Equals(obj)')
  - [GetHashCode](#Org-Reddragonit-BpmEngine-BusinessProcess-8 'Org.Reddragonit.BpmEngine.BusinessProcess.GetHashCode')
- [OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'Org.Reddragonit.BpmEngine.OnElementEvent')
- [OnElementAborted](#Org-Reddragonit-BpmEngine-OnElementAborted- 'Org.Reddragonit.BpmEngine.OnElementAborted')
- [OnProcessEvent](#Org-Reddragonit-BpmEngine-OnProcessEvent- 'Org.Reddragonit.BpmEngine.OnProcessEvent')
- [OnFlowComplete](#Org-Reddragonit-BpmEngine-OnFlowComplete- 'Org.Reddragonit.BpmEngine.OnFlowComplete')
- [OnProcessErrorEvent](#Org-Reddragonit-BpmEngine-OnProcessErrorEvent- 'Org.Reddragonit.BpmEngine.OnProcessErrorEvent')
- [OnStateChange](#Org-Reddragonit-BpmEngine-OnStateChange- 'Org.Reddragonit.BpmEngine.OnStateChange')
- [IsEventStartValid](#Org-Reddragonit-BpmEngine-IsEventStartValid- 'Org.Reddragonit.BpmEngine.IsEventStartValid')
- [IsProcessStartValid](#Org-Reddragonit-BpmEngine-IsProcessStartValid- 'Org.Reddragonit.BpmEngine.IsProcessStartValid')
- [IsFlowValid](#Org-Reddragonit-BpmEngine-IsFlowValid- 'Org.Reddragonit.BpmEngine.IsFlowValid')
- [ProcessTask](#Org-Reddragonit-BpmEngine-ProcessTask- 'Org.Reddragonit.BpmEngine.ProcessTask')
- [StartManualTask](#Org-Reddragonit-BpmEngine-StartManualTask- 'Org.Reddragonit.BpmEngine.StartManualTask')
- [StartUserTask](#Org-Reddragonit-BpmEngine-StartUserTask- 'Org.Reddragonit.BpmEngine.StartUserTask')
- [LogLine](#Org-Reddragonit-BpmEngine-LogLine- 'Org.Reddragonit.BpmEngine.LogLine')
- [LogException](#Org-Reddragonit-BpmEngine-LogException- 'Org.Reddragonit.BpmEngine.LogException')
- [LogLevels](#Org-Reddragonit-BpmEngine-LogLevels- 'Org.Reddragonit.BpmEngine.LogLevels')
  - [None](#Org-Reddragonit-BpmEngine-LogLevels-0 'Org.Reddragonit.BpmEngine.LogLevels.None')
  - [Fatal](#Org-Reddragonit-BpmEngine-LogLevels-1 'Org.Reddragonit.BpmEngine.LogLevels.Fatal')
  - [Error](#Org-Reddragonit-BpmEngine-LogLevels-2 'Org.Reddragonit.BpmEngine.LogLevels.Error')
  - [Info](#Org-Reddragonit-BpmEngine-LogLevels-3 'Org.Reddragonit.BpmEngine.LogLevels.Info')
  - [Debug](#Org-Reddragonit-BpmEngine-LogLevels-4 'Org.Reddragonit.BpmEngine.LogLevels.Debug')
- [ImageOuputTypes](#Org-Reddragonit-BpmEngine-ImageOuputTypes- 'Org.Reddragonit.BpmEngine.ImageOuputTypes')
  - [Jpeg](#Org-Reddragonit-BpmEngine-ImageOuputTypes-0 'Org.Reddragonit.BpmEngine.ImageOuputTypes.Jpeg')
  - [Png](#Org-Reddragonit-BpmEngine-ImageOuputTypes-1 'Org.Reddragonit.BpmEngine.ImageOuputTypes.Png')
  - [Bmp](#Org-Reddragonit-BpmEngine-ImageOuputTypes-2 'Org.Reddragonit.BpmEngine.ImageOuputTypes.Bmp')
- [InvalidProcessDefinitionException](#Org-Reddragonit-BpmEngine-InvalidProcessDefinitionException- 'Org.Reddragonit.BpmEngine.InvalidProcessDefinitionException')
  - [ProcessExceptions](#Org-Reddragonit-BpmEngine-InvalidProcessDefinitionException-0 'Org.Reddragonit.BpmEngine.InvalidProcessDefinitionException.ProcessExceptions')
- [MissingAttributeException](#Org-Reddragonit-BpmEngine-MissingAttributeException- 'Org.Reddragonit.BpmEngine.MissingAttributeException')
- [InvalidAttributeValueException](#Org-Reddragonit-BpmEngine-InvalidAttributeValueException- 'Org.Reddragonit.BpmEngine.InvalidAttributeValueException')
- [InvalidElementException](#Org-Reddragonit-BpmEngine-InvalidElementException- 'Org.Reddragonit.BpmEngine.InvalidElementException')
- [NotSuspendedException](#Org-Reddragonit-BpmEngine-NotSuspendedException- 'Org.Reddragonit.BpmEngine.NotSuspendedException')
- [IElement](#Org-Reddragonit-BpmEngine-Interfaces-IElement- 'Org.Reddragonit.BpmEngine.Interfaces.IElement')
  - [id](#Org-Reddragonit-BpmEngine-Interfaces-IElement-0 'Org.Reddragonit.BpmEngine.Interfaces.IElement.id')
  - [SubNodes](#Org-Reddragonit-BpmEngine-Interfaces-IElement-1 'Org.Reddragonit.BpmEngine.Interfaces.IElement.SubNodes')
  - [Item](#Org-Reddragonit-BpmEngine-Interfaces-IElement-2 'Org.Reddragonit.BpmEngine.Interfaces.IElement.Item')
  - [ExtensionElement](#Org-Reddragonit-BpmEngine-Interfaces-IElement-3 'Org.Reddragonit.BpmEngine.Interfaces.IElement.ExtensionElement')
  - [Debug(message)](#Org-Reddragonit-BpmEngine-Interfaces-IElement-4 'Org.Reddragonit.BpmEngine.Interfaces.IElement.Debug(message)')
  - [Debug(message,pars)](#Org-Reddragonit-BpmEngine-Interfaces-IElement-5 'Org.Reddragonit.BpmEngine.Interfaces.IElement.Debug(message,pars)')
  - [Info(message)](#Org-Reddragonit-BpmEngine-Interfaces-IElement-6 'Org.Reddragonit.BpmEngine.Interfaces.IElement.Info(message)')
  - [Info(message,pars)](#Org-Reddragonit-BpmEngine-Interfaces-IElement-7 'Org.Reddragonit.BpmEngine.Interfaces.IElement.Info(message,pars)')
  - [Error(message)](#Org-Reddragonit-BpmEngine-Interfaces-IElement-8 'Org.Reddragonit.BpmEngine.Interfaces.IElement.Error(message)')
  - [Error(message,pars)](#Org-Reddragonit-BpmEngine-Interfaces-IElement-9 'Org.Reddragonit.BpmEngine.Interfaces.IElement.Error(message,pars)')
  - [Fatal(message)](#Org-Reddragonit-BpmEngine-Interfaces-IElement-10 'Org.Reddragonit.BpmEngine.Interfaces.IElement.Fatal(message)')
  - [Fatal(message,pars)](#Org-Reddragonit-BpmEngine-Interfaces-IElement-11 'Org.Reddragonit.BpmEngine.Interfaces.IElement.Fatal(message,pars)')
  - [Exception(exception)](#Org-Reddragonit-BpmEngine-Interfaces-IElement-12 'Org.Reddragonit.BpmEngine.Interfaces.IElement.Exception(exception)')
- [IManualTask](#Org-Reddragonit-BpmEngine-Interfaces-IManualTask- 'Org.Reddragonit.BpmEngine.Interfaces.IManualTask')
  - [MarkComplete](#Org-Reddragonit-BpmEngine-Interfaces-IManualTask-0 'Org.Reddragonit.BpmEngine.Interfaces.IManualTask.MarkComplete')
- [IProcessInstance](#Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance- 'Org.Reddragonit.BpmEngine.Interfaces.IProcessInstance')
  - [Document](#Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-0 'Org.Reddragonit.BpmEngine.Interfaces.IProcessInstance.Document')
  - [CurrentState](#Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-1 'Org.Reddragonit.BpmEngine.Interfaces.IProcessInstance.CurrentState')
  - [StateLogLevel](#Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-2 'Org.Reddragonit.BpmEngine.Interfaces.IProcessInstance.StateLogLevel')
  - [Item](#Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-3 'Org.Reddragonit.BpmEngine.Interfaces.IProcessInstance.Item')
  - [Keys](#Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-4 'Org.Reddragonit.BpmEngine.Interfaces.IProcessInstance.Keys')
  - [Resume](#Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-5 'Org.Reddragonit.BpmEngine.Interfaces.IProcessInstance.Resume')
  - [Diagram(outputVariables,type)](#Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-6 'Org.Reddragonit.BpmEngine.Interfaces.IProcessInstance.Diagram(outputVariables,type)')
  - [Animate(outputVariables)](#Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-7 'Org.Reddragonit.BpmEngine.Interfaces.IProcessInstance.Animate(outputVariables)')
  - [Suspend](#Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-8 'Org.Reddragonit.BpmEngine.Interfaces.IProcessInstance.Suspend')
  - [WaitForCompletion](#Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-9 'Org.Reddragonit.BpmEngine.Interfaces.IProcessInstance.WaitForCompletion')
  - [WaitForCompletion(millisecondsTimeout)](#Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-10 'Org.Reddragonit.BpmEngine.Interfaces.IProcessInstance.WaitForCompletion(millisecondsTimeout)')
  - [WaitForCompletion(timeout)](#Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-11 'Org.Reddragonit.BpmEngine.Interfaces.IProcessInstance.WaitForCompletion(timeout)')
  - [WaitForCompletion(millisecondsTimeout,exitContext)](#Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-12 'Org.Reddragonit.BpmEngine.Interfaces.IProcessInstance.WaitForCompletion(millisecondsTimeout,exitContext)')
  - [WaitForCompletion(timeout,exitContext)](#Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-13 'Org.Reddragonit.BpmEngine.Interfaces.IProcessInstance.WaitForCompletion(timeout,exitContext)')
  - [GetUserTask(taskID)](#Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-14 'Org.Reddragonit.BpmEngine.Interfaces.IProcessInstance.GetUserTask(taskID)')
  - [GetManualTask(taskID)](#Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-15 'Org.Reddragonit.BpmEngine.Interfaces.IProcessInstance.GetManualTask(taskID)')
- [IReadonlyVariables](#Org-Reddragonit-BpmEngine-Interfaces-IReadonlyVariables- 'Org.Reddragonit.BpmEngine.Interfaces.IReadonlyVariables')
  - [Item](#Org-Reddragonit-BpmEngine-Interfaces-IReadonlyVariables-0 'Org.Reddragonit.BpmEngine.Interfaces.IReadonlyVariables.Item')
  - [Keys](#Org-Reddragonit-BpmEngine-Interfaces-IReadonlyVariables-1 'Org.Reddragonit.BpmEngine.Interfaces.IReadonlyVariables.Keys')
  - [FullKeys](#Org-Reddragonit-BpmEngine-Interfaces-IReadonlyVariables-2 'Org.Reddragonit.BpmEngine.Interfaces.IReadonlyVariables.FullKeys')
  - [Error](#Org-Reddragonit-BpmEngine-Interfaces-IReadonlyVariables-3 'Org.Reddragonit.BpmEngine.Interfaces.IReadonlyVariables.Error')
- [ISequenceFlow](#Org-Reddragonit-BpmEngine-Interfaces-ISequenceFlow- 'Org.Reddragonit.BpmEngine.Interfaces.ISequenceFlow')
  - [conditionExpression](#Org-Reddragonit-BpmEngine-Interfaces-ISequenceFlow-0 'Org.Reddragonit.BpmEngine.Interfaces.ISequenceFlow.conditionExpression')
- [IStepElement](#Org-Reddragonit-BpmEngine-Interfaces-IStepElement- 'Org.Reddragonit.BpmEngine.Interfaces.IStepElement')
  - [Process](#Org-Reddragonit-BpmEngine-Interfaces-IStepElement-0 'Org.Reddragonit.BpmEngine.Interfaces.IStepElement.Process')
  - [SubProcess](#Org-Reddragonit-BpmEngine-Interfaces-IStepElement-1 'Org.Reddragonit.BpmEngine.Interfaces.IStepElement.SubProcess')
  - [Lane](#Org-Reddragonit-BpmEngine-Interfaces-IStepElement-2 'Org.Reddragonit.BpmEngine.Interfaces.IStepElement.Lane')
- [ITask](#Org-Reddragonit-BpmEngine-Interfaces-ITask- 'Org.Reddragonit.BpmEngine.Interfaces.ITask')
  - [Signal(signal)](#Org-Reddragonit-BpmEngine-Interfaces-ITask-0 'Org.Reddragonit.BpmEngine.Interfaces.ITask.Signal(signal)')
  - [Escalate](#Org-Reddragonit-BpmEngine-Interfaces-ITask-1 'Org.Reddragonit.BpmEngine.Interfaces.ITask.Escalate')
  - [EmitMessage(message)](#Org-Reddragonit-BpmEngine-Interfaces-ITask-2 'Org.Reddragonit.BpmEngine.Interfaces.ITask.EmitMessage(message)')
  - [EmitError(error)](#Org-Reddragonit-BpmEngine-Interfaces-ITask-3 'Org.Reddragonit.BpmEngine.Interfaces.ITask.EmitError(error)')
- [IUserTask](#Org-Reddragonit-BpmEngine-Interfaces-IUserTask- 'Org.Reddragonit.BpmEngine.Interfaces.IUserTask')
  - [UserID](#Org-Reddragonit-BpmEngine-Interfaces-IUserTask-0 'Org.Reddragonit.BpmEngine.Interfaces.IUserTask.UserID')
- [IVariables](#Org-Reddragonit-BpmEngine-Interfaces-IVariables- 'Org.Reddragonit.BpmEngine.Interfaces.IVariables')
  - [Item](#Org-Reddragonit-BpmEngine-Interfaces-IVariables-0 'Org.Reddragonit.BpmEngine.Interfaces.IVariables.Item')
  - [Keys](#Org-Reddragonit-BpmEngine-Interfaces-IVariables-1 'Org.Reddragonit.BpmEngine.Interfaces.IVariables.Keys')
  - [FullKeys](#Org-Reddragonit-BpmEngine-Interfaces-IVariables-2 'Org.Reddragonit.BpmEngine.Interfaces.IVariables.FullKeys')
- [sFile](#Org-Reddragonit-BpmEngine-sFile- 'Org.Reddragonit.BpmEngine.sFile')
  - [#ctor(name,extension)](#Org-Reddragonit-BpmEngine-sFile-4 'Org.Reddragonit.BpmEngine.sFile.#ctor(name,extension)')
  - [#ctor(name,extension,content)](#Org-Reddragonit-BpmEngine-sFile-5 'Org.Reddragonit.BpmEngine.sFile.#ctor(name,extension,content)')
  - [#ctor(name,extension,contentType,content)](#Org-Reddragonit-BpmEngine-sFile-6 'Org.Reddragonit.BpmEngine.sFile.#ctor(name,extension,contentType,content)')
  - [Name](#Org-Reddragonit-BpmEngine-sFile-0 'Org.Reddragonit.BpmEngine.sFile.Name')
  - [Extension](#Org-Reddragonit-BpmEngine-sFile-1 'Org.Reddragonit.BpmEngine.sFile.Extension')
  - [ContentType](#Org-Reddragonit-BpmEngine-sFile-2 'Org.Reddragonit.BpmEngine.sFile.ContentType')
  - [Content](#Org-Reddragonit-BpmEngine-sFile-3 'Org.Reddragonit.BpmEngine.sFile.Content')
- [sProcessRuntimeConstant](#Org-Reddragonit-BpmEngine-sProcessRuntimeConstant- 'Org.Reddragonit.BpmEngine.sProcessRuntimeConstant')
  - [#ctor(name,value)](#Org-Reddragonit-BpmEngine-sProcessRuntimeConstant-2 'Org.Reddragonit.BpmEngine.sProcessRuntimeConstant.#ctor(name,value)')
  - [Name](#Org-Reddragonit-BpmEngine-sProcessRuntimeConstant-0 'Org.Reddragonit.BpmEngine.sProcessRuntimeConstant.Name')
  - [Value](#Org-Reddragonit-BpmEngine-sProcessRuntimeConstant-1 'Org.Reddragonit.BpmEngine.sProcessRuntimeConstant.Value')

<a name="Org-Reddragonit-BpmEngine-BusinessProcess-"></a>
## BusinessProcess `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This class is the primary class for the library.  It implements a Business Process by constructing the object using a BPMN 2.0 compliant definition.
            This is followed by assigning delegates for handling the specific process events and then starting the process.  A process can also be suspended and 
            the suspended state loaded and resumed.  It can also be cloned, including the current state and delegates in order to have more than once instance 
            of the given process executing.

<a name="Org-Reddragonit-BpmEngine-BusinessProcess-2"></a>
### #ctor(doc,constants,logLine,logException,onEventStarted,onEventCompleted,onEventError,onTaskStarted,onTaskCompleted,onTaskError,onProcessStarted,onProcessCompleted,onProcessError,onSequenceFlowCompleted,onMessageFlowCompleted,onGatewayStarted,onGatewayCompleted,onGatewayError,onSubProcessStarted,onSubProcessCompleted,onSubProcessError,onStateChange,onElementAborted,isEventStartValid,isProcessStartValid,isFlowValid,processBusinessRuleTask,beginManualTask,processRecieveTask,processScriptTask,processSendTask,processServiceTask,processTask,beginUserTask) `constructor`

##### Summary

Creates a new instance of the BusinessProcess passing it the definition, StateLogLevel, runtime constants and LogLine delegate

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| doc | [T:System.Xml.XmlDocument](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Xml.XmlDocument 'T:System.Xml.XmlDocument') | The Xml Document containing the BPMN 2.0 definition |
| constants | [T:Org.Reddragonit.BpmEngine.sProcessRuntimeConstant[]](#Org-Reddragonit-BpmEngine-sProcessRuntimeConstant- 'T:Org.Reddragonit.BpmEngine.sProcessRuntimeConstant[]') | An array of runtime constants that are set for this particular instance of the process |
| logLine | [T:Org.Reddragonit.BpmEngine.LogLine](#Org-Reddragonit-BpmEngine-LogLine- 'T:Org.Reddragonit.BpmEngine.LogLine') | The LogLine delegate called to append a log line entry from the process |
| logException | [T:Org.Reddragonit.BpmEngine.LogException](#Org-Reddragonit-BpmEngine-LogException- 'T:Org.Reddragonit.BpmEngine.LogException') | The LogException delegate called to append a logged exception from the process |
| [onEventStarted](#Org-Reddragonit-BpmEngine-BusinessProcess-2-onEventStarted 'onEventStarted') | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | The OnEventStarted delegate called when an event starts |
| [onEventCompleted](#Org-Reddragonit-BpmEngine-BusinessProcess-2-onEventCompleted 'onEventCompleted') | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | The OnEventCompleted delegate called when an event completes |
| [onEventError](#Org-Reddragonit-BpmEngine-BusinessProcess-2-onEventError 'onEventError') | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | The OnEventError delegate called when an Event has an error |
| [onTaskStarted](#Org-Reddragonit-BpmEngine-BusinessProcess-2-onTaskStarted 'onTaskStarted') | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | The OnTaskStarted delegate called when an Task starts |
| [onTaskCompleted](#Org-Reddragonit-BpmEngine-BusinessProcess-2-onTaskCompleted 'onTaskCompleted') | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | The OnTaskCompleted delegate called when an Task completes |
| [onTaskError](#Org-Reddragonit-BpmEngine-BusinessProcess-2-onTaskError 'onTaskError') | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | The OnTaskError delegate called when an Task has an error |
| [onProcessStarted](#Org-Reddragonit-BpmEngine-BusinessProcess-2-onProcessStarted 'onProcessStarted') | [T:Org.Reddragonit.BpmEngine.OnProcessEvent](#Org-Reddragonit-BpmEngine-OnProcessEvent- 'T:Org.Reddragonit.BpmEngine.OnProcessEvent') | The OnProcessStarted delegate called when an Process starts |
| [onProcessCompleted](#Org-Reddragonit-BpmEngine-BusinessProcess-2-onProcessCompleted 'onProcessCompleted') | [T:Org.Reddragonit.BpmEngine.OnProcessEvent](#Org-Reddragonit-BpmEngine-OnProcessEvent- 'T:Org.Reddragonit.BpmEngine.OnProcessEvent') | The OnProcessCompleted delegate called when an Process completes |
| [onProcessError](#Org-Reddragonit-BpmEngine-BusinessProcess-2-onProcessError 'onProcessError') | [T:Org.Reddragonit.BpmEngine.OnProcessErrorEvent](#Org-Reddragonit-BpmEngine-OnProcessErrorEvent- 'T:Org.Reddragonit.BpmEngine.OnProcessErrorEvent') | The OnProcessError delegate called when an Process has an error |
| [onSequenceFlowCompleted](#Org-Reddragonit-BpmEngine-BusinessProcess-2-onSequenceFlowCompleted 'onSequenceFlowCompleted') | [T:Org.Reddragonit.BpmEngine.OnFlowComplete](#Org-Reddragonit-BpmEngine-OnFlowComplete- 'T:Org.Reddragonit.BpmEngine.OnFlowComplete') | The OnSequenceFlowCompleted delegate called when a sequence flow completes |
| [onMessageFlowCompleted](#Org-Reddragonit-BpmEngine-BusinessProcess-2-onMessageFlowCompleted 'onMessageFlowCompleted') | [T:Org.Reddragonit.BpmEngine.OnFlowComplete](#Org-Reddragonit-BpmEngine-OnFlowComplete- 'T:Org.Reddragonit.BpmEngine.OnFlowComplete') | The OnMessageFlowCompleted delegate called when a message flow completes |
| [onGatewayStarted](#Org-Reddragonit-BpmEngine-BusinessProcess-2-onGatewayStarted 'onGatewayStarted') | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | The OnGatewayStarted delegate called when an Gateway starts |
| [onGatewayCompleted](#Org-Reddragonit-BpmEngine-BusinessProcess-2-onGatewayCompleted 'onGatewayCompleted') | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | The OnGatewayCompleted delegate called when an Gateway completes |
| [onGatewayError](#Org-Reddragonit-BpmEngine-BusinessProcess-2-onGatewayError 'onGatewayError') | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | The OnGatewayError delegate called when an Gateway has an error |
| [onSubProcessStarted](#Org-Reddragonit-BpmEngine-BusinessProcess-2-onSubProcessStarted 'onSubProcessStarted') | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | The OnSubProcessStarted delegate called when an SubProcess starts |
| [onSubProcessCompleted](#Org-Reddragonit-BpmEngine-BusinessProcess-2-onSubProcessCompleted 'onSubProcessCompleted') | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | The OnSubProcessCompleted delegate called when an SubProcess completes |
| [onSubProcessError](#Org-Reddragonit-BpmEngine-BusinessProcess-2-onSubProcessError 'onSubProcessError') | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | The OnSubProcessError delegate called when an SubProcess has an error |
| [onStateChange](#Org-Reddragonit-BpmEngine-BusinessProcess-2-onStateChange 'onStateChange') | [T:Org.Reddragonit.BpmEngine.OnStateChange](#Org-Reddragonit-BpmEngine-OnStateChange- 'T:Org.Reddragonit.BpmEngine.OnStateChange') | The OnStateChange delegate called when the process state document has changed |
| [onElementAborted](#Org-Reddragonit-BpmEngine-BusinessProcess-2-onElementAborted 'onElementAborted') | [T:Org.Reddragonit.BpmEngine.OnElementAborted](#Org-Reddragonit-BpmEngine-OnElementAborted- 'T:Org.Reddragonit.BpmEngine.OnElementAborted') | The OnElementAborted delegate called when an element is aborted within the process |
| [isEventStartValid](#Org-Reddragonit-BpmEngine-BusinessProcess-2-isEventStartValid 'isEventStartValid') | [T:Org.Reddragonit.BpmEngine.IsEventStartValid](#Org-Reddragonit-BpmEngine-IsEventStartValid- 'T:Org.Reddragonit.BpmEngine.IsEventStartValid') | The IsEventStartValid delegate called to validate if an event can start |
| [isProcessStartValid](#Org-Reddragonit-BpmEngine-BusinessProcess-2-isProcessStartValid 'isProcessStartValid') | [T:Org.Reddragonit.BpmEngine.IsProcessStartValid](#Org-Reddragonit-BpmEngine-IsProcessStartValid- 'T:Org.Reddragonit.BpmEngine.IsProcessStartValid') | The IsProcessStartValid delegate called to validate if a process is valid to start |
| [isFlowValid](#Org-Reddragonit-BpmEngine-BusinessProcess-2-isFlowValid 'isFlowValid') | [T:Org.Reddragonit.BpmEngine.IsFlowValid](#Org-Reddragonit-BpmEngine-IsFlowValid- 'T:Org.Reddragonit.BpmEngine.IsFlowValid') | The IsFlowValid delegate called to validate if a flow is valid to run |
| [processBusinessRuleTask](#Org-Reddragonit-BpmEngine-BusinessProcess-2-processBusinessRuleTask 'processBusinessRuleTask') | [T:Org.Reddragonit.BpmEngine.ProcessTask](#Org-Reddragonit-BpmEngine-ProcessTask- 'T:Org.Reddragonit.BpmEngine.ProcessTask') | The ProcessBusinessRuleTask delegate called to execute a Business Rule Task |
| [beginManualTask](#Org-Reddragonit-BpmEngine-BusinessProcess-2-beginManualTask 'beginManualTask') | [T:Org.Reddragonit.BpmEngine.StartManualTask](#Org-Reddragonit-BpmEngine-StartManualTask- 'T:Org.Reddragonit.BpmEngine.StartManualTask') | The BeginManualTask delegate called to start a Manual Task |
| processRecieveTask | [T:Org.Reddragonit.BpmEngine.ProcessTask](#Org-Reddragonit-BpmEngine-ProcessTask- 'T:Org.Reddragonit.BpmEngine.ProcessTask') | The ProcessRecieveTask delegate called to execute a Recieve Task |
| processScriptTask | [T:Org.Reddragonit.BpmEngine.ProcessTask](#Org-Reddragonit-BpmEngine-ProcessTask- 'T:Org.Reddragonit.BpmEngine.ProcessTask') | The ProcessScriptTask delegate called to execute a Script Task.  This is called after any internal script extension elements have been processed. |
| processSendTask | [T:Org.Reddragonit.BpmEngine.ProcessTask](#Org-Reddragonit-BpmEngine-ProcessTask- 'T:Org.Reddragonit.BpmEngine.ProcessTask') | The ProcessSendTask delegate called to exeucte a Send Task. |
| processServiceTask | [T:Org.Reddragonit.BpmEngine.ProcessTask](#Org-Reddragonit-BpmEngine-ProcessTask- 'T:Org.Reddragonit.BpmEngine.ProcessTask') | The ProcessServiceTask delegate called to execute a Service Task |
| processTask | [T:Org.Reddragonit.BpmEngine.ProcessTask](#Org-Reddragonit-BpmEngine-ProcessTask- 'T:Org.Reddragonit.BpmEngine.ProcessTask') | The ProcessTask delegate called to execute a Task |
| [beginUserTask](#Org-Reddragonit-BpmEngine-BusinessProcess-2-beginUserTask 'beginUserTask') | [T:Org.Reddragonit.BpmEngine.StartUserTask](#Org-Reddragonit-BpmEngine-StartUserTask- 'T:Org.Reddragonit.BpmEngine.StartUserTask') | The BeginUserTask delegate called to start a User Task |


###### Parameter Code


<a name="Org-Reddragonit-BpmEngine-BusinessProcess-2-onEventStarted"></a>
###### onEventStarted
```
public void OnEventStarted(IStepElement Event, IReadonlyVariables variables);{
                Console.WriteLine("Event {0} inside process {1} has been started with the following variables:",Event.id,Event.Process.id);
                foreach (string key in variables.FullKeys){
                    Console.WriteLine("\t{0}:{1}",key,variables[key]);
                }
            }
```

<a name="Org-Reddragonit-BpmEngine-BusinessProcess-2-onEventCompleted"></a>
###### onEventCompleted
```
public void OnEventCompleted(IStepElement Event, IReadonlyVariables variables){
                Console.WriteLine("Event {0} inside process {1} has completed with the following variables:",Event.id,Event.Process.id);
                foreach (string key in variables.FullKeys){
                    Console.WriteLine("\t{0}:{1}",key,variables[key]);
                }
            }
```

<a name="Org-Reddragonit-BpmEngine-BusinessProcess-2-onEventError"></a>
###### onEventError
```
public void OnEventError(IStepElement Event, IReadonlyVariables variables){
                    Console.WriteLine("Event {0} inside process {1} had the error {2} occur with the following variables:",new object[]{Event.id,Event.Process.id,variables.Error.Message});
                    foreach (string key in variables.FullKeys){
                        Console.WriteLine("\t{0}:{1}",key,variables[key]);
                    }
                }
```

<a name="Org-Reddragonit-BpmEngine-BusinessProcess-2-onTaskStarted"></a>
###### onTaskStarted
```
public void OnTaskStarted(IStepElement task, IReadonlyVariables variables){
                    Console.WriteLine("Task {0} inside process {1} has been started with the following variables:",task.id,task.Process.id);
                    foreach (string key in variables.FullKeys){
                        Console.WriteLine("\t{0}:{1}",key,variables[key]);
                    }
                }
```

<a name="Org-Reddragonit-BpmEngine-BusinessProcess-2-onTaskCompleted"></a>
###### onTaskCompleted
```
public void OnTaskCompleted(IStepElement task, IReadonlyVariables variables)
                    Console.WriteLine("Task {0} inside process {1} has completed with the following variables:",task.id,task.Process.id);
                    foreach (string key in variables.FullKeys){
                        Console.WriteLine("\t{0}:{1}",key,variables[key]);
                    }
                }
```

<a name="Org-Reddragonit-BpmEngine-BusinessProcess-2-onTaskError"></a>
###### onTaskError
```
public void OnTaskError(IStepElement task, IReadonlyVariables variables){
                    Console.WriteLine("Task {0} inside process {1} had the error {2} occur with the following variables:",new object[]{task.id,Event.task.id,variables.Error.Message});
                    foreach (string key in variables.FullKeys){
                        Console.WriteLine("\t{0}:{1}",key,variables[key]);
                    }
                }
```

<a name="Org-Reddragonit-BpmEngine-BusinessProcess-2-onProcessStarted"></a>
###### onProcessStarted
```
public void OnProcessStarted(IElement process, IReadonlyVariables variables){
                    Console.WriteLine("Process {0} has been started with the following variables:",process.id);
                    foreach (string key in variables.FullKeys){
                        Console.WriteLine("\t{0}:{1}",key,variables[key]);
                    }
                }
```

<a name="Org-Reddragonit-BpmEngine-BusinessProcess-2-onProcessCompleted"></a>
###### onProcessCompleted
```
public void OnProcessCompleted(IElement process, IReadonlyVariables variables){
                    Console.WriteLine("Process {0} has completed with the following variables:",process.id);
                    foreach (string key in variables.FullKeys){
                        Console.WriteLine("\t{0}:{1}",key,variables[key]);
                    }
                }
```

<a name="Org-Reddragonit-BpmEngine-BusinessProcess-2-onProcessError"></a>
###### onProcessError
```
public void OnProcessError(IElement process, IElement sourceElement, IReadonlyVariables variables){
                    Console.WriteLine("Element {0} inside process {1} had the error {2} occur with the following variables:",new object[]{sourceElement.id,process.id,variables.Error.Message});
                    foreach (string key in variables.FullKeys){
                        Console.WriteLine("\t{0}:{1}",key,variables[key]);
                    }
                }
```

<a name="Org-Reddragonit-BpmEngine-BusinessProcess-2-onSequenceFlowCompleted"></a>
###### onSequenceFlowCompleted
```
public void OnSequenceFlowCompleted(IElement flow, IReadonlyVariables variables){
                    Console.WriteLine("Sequence Flow {0} has been completed with the following variables:",flow.id);
                    foreach (string key in variables.FullKeys){
                        Console.WriteLine("\t{0}:{1}",key,variables[key]);
                    }
                }
```

<a name="Org-Reddragonit-BpmEngine-BusinessProcess-2-onMessageFlowCompleted"></a>
###### onMessageFlowCompleted
```
public void OnMessageFlowCompleted(IElement flow, IReadonlyVariables variables){
                    Console.WriteLine("Message Flow {0} has been completed with the following variables:",flow.id);
                    foreach (string key in variables.FullKeys){
                        Console.WriteLine("\t{0}:{1}",key,variables[key]);
                    }
                }
```

<a name="Org-Reddragonit-BpmEngine-BusinessProcess-2-onGatewayStarted"></a>
###### onGatewayStarted
```
public void OnGatewayStarted(IStepElement gateway, IReadonlyVariables variables){
                    Console.WriteLine("Gateway {0} inside process {1} has been started with the following variables:",gateway.id,gateway.Process.id);
                    foreach (string key in variables.FullKeys){
                        Console.WriteLine("\t{0}:{1}",key,variables[key]);
                    }
                }
```

<a name="Org-Reddragonit-BpmEngine-BusinessProcess-2-onGatewayCompleted"></a>
###### onGatewayCompleted
```
public void OnGatewayCompleted(IStepElement gateway, IReadonlyVariables variables){
                    Console.WriteLine("Gateway {0} inside process {1} has completed with the following variables:",gateway.id,gateway.Process.id);
                    foreach (string key in variables.FullKeys){
                        Console.WriteLine("\t{0}:{1}",key,variables[key]);
                    }
                }
```

<a name="Org-Reddragonit-BpmEngine-BusinessProcess-2-onGatewayError"></a>
###### onGatewayError
```
public void OnGatewayError(IStepElement gateway, IReadonlyVariables variables){
                    Console.WriteLine("Gateway {0} inside process {1} had the error {2} occur with the following variables:",new object[]{gateway.id,gateway.Process.id,variables.Error.Message});
                    foreach (string key in variables.FullKeys){
                        Console.WriteLine("\t{0}:{1}",key,variables[key]);
                    }
                }
```

<a name="Org-Reddragonit-BpmEngine-BusinessProcess-2-onSubProcessStarted"></a>
###### onSubProcessStarted
```
public void OnSubProcessStarted(IStepElement SubProcess, IReadonlyVariables variables){
                    Console.WriteLine("Sub Process {0} inside process {1} has been started with the following variables:",SubProcess.id,SubProcess.Process.id);
                    foreach (string key in variables.FullKeys){
                        Console.WriteLine("\t{0}:{1}",key,variables[key]);
                    }
                }
```

<a name="Org-Reddragonit-BpmEngine-BusinessProcess-2-onSubProcessCompleted"></a>
###### onSubProcessCompleted
```
public void OnSubProcessCompleted(IStepElement SubProcess, IReadonlyVariables variables){
                    Console.WriteLine("Sub Process {0} inside process {1} has completed with the following variables:",SubProcess.id,SubProcess.Process.id);
                    foreach (string key in variables.FullKeys){
                        Console.WriteLine("\t{0}:{1}",key,variables[key]);
                    }
                }
```

<a name="Org-Reddragonit-BpmEngine-BusinessProcess-2-onSubProcessError"></a>
###### onSubProcessError
```
public void OnSubProcessError(IStepElement SubProcess, IReadonlyVariables variables){
                    Console.WriteLine("Sub Process {0} inside process {1} had the error {2} occur with the following variables:",new object[]{SubProcess.id,SubProcess.Process.id,variables.Error.Message});
                    foreach (string key in variables.FullKeys){
                        Console.WriteLine("\t{0}:{1}",key,variables[key]);
                    }
                }
```

<a name="Org-Reddragonit-BpmEngine-BusinessProcess-2-onStateChange"></a>
###### onStateChange
```
public void OnStateChange(XmlDocument stateDocument){
                    Console.WriteLine("Current Process State: \n{0}",stateDocument.OuterXML);
                }
```

<a name="Org-Reddragonit-BpmEngine-BusinessProcess-2-onElementAborted"></a>
###### onElementAborted
```
public void OnStepAborted(IElement element, IElement source, IReadonlyVariables variables){
                    Console.WriteLine("Element {0} inside process {1} has been aborted by {2} with the following variables:",element.id,element.Process.id,source.id);
                    foreach (string key in variables.FullKeys){
                        Console.WriteLine("\t{0}:{1}",key,variables[key]);
                    }
                }
```

<a name="Org-Reddragonit-BpmEngine-BusinessProcess-2-isEventStartValid"></a>
###### isEventStartValid
```
XML:
            <bpmn:startEvent id="StartEvent_0ikjhwl">
             <bpmn:extensionElements>
               <DateRange start="2020-01-01 00:00:00" end="2020-12-31 11:59:59"/>
             </bpmn:extensionElements>
             <bpmn:outgoing>SequenceFlow_1kh3jxa</bpmn:outgoing>
            </bpmn:startEvent>
            
            
            public bool IsEventStartValid(IStepElement Event, IVariables variables){
                if (Event.ExtensionElement != null){
                    foreach (XmlNode xn in Event.ExtensionElement.SubNodes){
                        if (xn.NodeType == XmlNodeType.Element)
                        {
                            if (xn.Name=="DateRange"){
                                return DateTime.Now.Ticks >= DateTime.Parse(xn.Attributes["start"].Value) && DateTime.Now.Ticks <= DateTime.Parse(xn.Attributes["end"].Value);
                            }
                        }
                    }
                }
                return true;
            }
```

<a name="Org-Reddragonit-BpmEngine-BusinessProcess-2-isProcessStartValid"></a>
###### isProcessStartValid
```
XML:
            <bpmn:process id="Process_1" isExecutable="false">
             ...
             <bpmn:extensionElements>
               <DateRange start="2020-01-01 00:00:00" end="2020-12-31 11:59:59"/>
             </bpmn:extensionElements>
            </bpmn:process>
            
            
            public bool IsProcessStartValid(IElement process, IVariables variables){
                if (process.ExtensionElement != null){
                    foreach (XmlNode xn in process.ExtensionElement.SubNodes){
                        if (xn.NodeType == XmlNodeType.Element)
                        {
                            if (xn.Name=="DateRange"){
                                return DateTime.Now.Ticks >= DateTime.Parse(xn.Attributes["start"].Value) && DateTime.Now.Ticks <= DateTime.Parse(xn.Attributes["end"].Value);
                            }
                        }
                    }
                }
                return true;
            }
```

<a name="Org-Reddragonit-BpmEngine-BusinessProcess-2-isFlowValid"></a>
###### isFlowValid
```
XML:
            <bpmn:outgoing>SequenceFlow_1jma3bu
             <bpmn:extensionElements>
               <DateRange start="2020-01-01 00:00:00" end="2020-12-31 11:59:59"/>
             </bpmn:extensionElements>
            </bpmn:outgoing>
            
            
            public bool IsFlowValid(IElement flow, IVariables variables){
                if (flow.ExtensionElement != null){
                    foreach (XmlNode xn in flow.ExtensionElement.SubNodes){
                        if (xn.NodeType == XmlNodeType.Element)
                        {
                            if (xn.Name=="DateRange"){
                                return DateTime.Now.Ticks >= DateTime.Parse(xn.Attributes["start"].Value) && DateTime.Now.Ticks <= DateTime.Parse(xn.Attributes["end"].Value);
                            }
                        }
                    }
                }
                return true;
            }
```

<a name="Org-Reddragonit-BpmEngine-BusinessProcess-2-processBusinessRuleTask"></a>
###### processBusinessRuleTask
```
XML:
            <bpmn:businessRuleTask id="BusinessRule_0ikjhwl">
             <bpmn:extensionElements>
               <Analysis outputVariable="averageCost" inputs="Cost" formula="Average"/>
               <Analysis outputVariable="totalQuantity" inputs="Quantity" formula="Sum"/>
             </bpmn:extensionElements>
             <bpmn:outgoing>SequenceFlow_1kh3jxa</bpmn:outgoing>
            </bpmn:startEvent>
            
            
            public void ProcessBusinessRuleTask(ITask task)
                if (task.ExtensionElement != null){
                    foreach (XmlNode xn in task.ExtensionElement.SubNodes){
                        if (xn.NodeType == XmlNodeType.Element)
                        {
                            if (xn.Name=="Analysis"){
                                switch(xn.Attributes["formula"].Value){
                                    case "Average":
                                        decimal avgSum=0;
                                        decimal avgCount=0;
                                        foreach (Hashtable item in task["Items"]){
                                            if (item.ContainsKey(xn.Attributes["inputs"].Value)){
                                                avgSum+=(decimal)item[xn.Attributes["inputs"].Value];
                                                avgCount++;
                                            }
                                        }
                                        task[xn.Attriubtes["outputVariable"].Value] = avgSum/avgCount;
                                        break;
                                    case "Sum":
                                        decimal sum=0;
                                        foreach (Hashtable item in task["Items"]){
                                            if (item.ContainsKey(xn.Attributes["inputs"].Value)){
                                                sum+=(decimal)item[xn.Attributes["inputs"].Value];
                                            }
                                        }
                                        task[xn.Attriubtes["outputVariable"].Value] = sum;
                                        break;
                                }
                            }
                        }
                    }
                }
            }
```

<a name="Org-Reddragonit-BpmEngine-BusinessProcess-2-beginManualTask"></a>
###### beginManualTask
```
XML:
            <bpmn:manualTask id="ManualTask_0ikjhwl">
             <bpmn:extensionElements>
               <Question prompt="What is the answer to the life, universe and everything" answer_property="answer"/>
             </bpmn:extensionElements>
             <bpmn:outgoing>SequenceFlow_1kh3jxa</bpmn:outgoing>
            </bpmn:startEvent>
            
            
            public void BeginManualTask(IManualTask task)
                if (task.ExtensionElement != null){
                    foreach (XmlNode xn in task.ExtensionElement.SubNodes){
                        if (xn.NodeType == XmlNodeType.Element)
                        {
                            if (xn.Name=="Question"){
                                Console.WriteLine(string.format("{0}?",xn.Attributes["prompt"].Value));
                                task[xn.Attributes["answer_property"].Value] = Console.ReadLine();
                            }
                        }
                    }
                }
                task.MarkComplete();
            }
```

<a name="Org-Reddragonit-BpmEngine-BusinessProcess-2-beginUserTask"></a>
###### beginUserTask
```
XML:
            <bpmn:userTask id="UserTask_0ikjhwl">
             <bpmn:extensionElements>
               <Question prompt="What is the answer to the life, universe and everything" answer_property="answer"/>
             </bpmn:extensionElements>
             <bpmn:outgoing>SequenceFlow_1kh3jxa</bpmn:outgoing>
            </bpmn:startEvent>
            
            
            public void BeginUserTask(IUserTask task)
                if (task.ExtensionElement != null){
                    foreach (XmlNode xn in task.ExtensionElement.SubNodes){
                        if (xn.NodeType == XmlNodeType.Element)
                        {
                            if (xn.Name=="Question"){
                                Console.WriteLine(string.format("{0}?",xn.Attributes["prompt"].Value));
                                task[xn.Attributes["answer_property"].Value] = Console.ReadLine();
                                Console.WriteLine("Who Are You?");
                                task.UserID = Console.ReadLine();
                            }
                        }
                    }
                }
                task.MarkComplete();
            }
```

<a name="Org-Reddragonit-BpmEngine-BusinessProcess-0"></a>
### Document `property`

##### Summary

The XML Document that was supplied to the constructor containing the BPMN 2.0 definition

<a name="Org-Reddragonit-BpmEngine-BusinessProcess-1"></a>
### Item `property`

##### Summary

This is used to access the values of the process runtime and definition constants

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | [T:m(System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:m(System.String 'T:m(System.String') | The name of the variable |


<a name="Org-Reddragonit-BpmEngine-BusinessProcess-3"></a>
### LoadState(doc,autoResume,logLine,logException,onEventStarted,onEventCompleted,onEventError,onTaskStarted,onTaskCompleted,onTaskError,onProcessStarted,onProcessCompleted,onProcessError,onSequenceFlowCompleted,onMessageFlowCompleted,onGatewayStarted,onGatewayCompleted,onGatewayError,onSubProcessStarted,onSubProcessCompleted,onSubProcessError,onStateChange,onElementAborted,isEventStartValid,isProcessStartValid,isFlowValid,processBusinessRuleTask,beginManualTask,processRecieveTask,processScriptTask,processSendTask,processServiceTask,processTask,beginUserTask,stateLogLevel) `method`

##### Summary

Called to load a Process Instance from a stored State Document

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| doc | [T:System.Xml.XmlDocument](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Xml.XmlDocument 'T:System.Xml.XmlDocument') | The process state document |
| autoResume | [T:System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'T:System.Boolean') | set true if the process was suspended and needs to resume once loaded |
| logLine | [T:Org.Reddragonit.BpmEngine.LogLine](#Org-Reddragonit-BpmEngine-LogLine- 'T:Org.Reddragonit.BpmEngine.LogLine') | Used to replace existing process delegate specific for this instance |
| logException | [T:Org.Reddragonit.BpmEngine.LogException](#Org-Reddragonit-BpmEngine-LogException- 'T:Org.Reddragonit.BpmEngine.LogException') | Used to replace existing process delegate specific for this instance |
| onEventStarted | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | Used to replace existing process delegate specific for this instance |
| onEventCompleted | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | Used to replace existing process delegate specific for this instance |
| onEventError | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | Used to replace existing process delegate specific for this instance |
| onTaskStarted | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | Used to replace existing process delegate specific for this instance |
| onTaskCompleted | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | Used to replace existing process delegate specific for this instance |
| onTaskError | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | Used to replace existing process delegate specific for this instance |
| onProcessStarted | [T:Org.Reddragonit.BpmEngine.OnProcessEvent](#Org-Reddragonit-BpmEngine-OnProcessEvent- 'T:Org.Reddragonit.BpmEngine.OnProcessEvent') | Used to replace existing process delegate specific for this instance |
| onProcessCompleted | [T:Org.Reddragonit.BpmEngine.OnProcessEvent](#Org-Reddragonit-BpmEngine-OnProcessEvent- 'T:Org.Reddragonit.BpmEngine.OnProcessEvent') | Used to replace existing process delegate specific for this instance |
| onProcessError | [T:Org.Reddragonit.BpmEngine.OnProcessErrorEvent](#Org-Reddragonit-BpmEngine-OnProcessErrorEvent- 'T:Org.Reddragonit.BpmEngine.OnProcessErrorEvent') | Used to replace existing process delegate specific for this instance |
| onSequenceFlowCompleted | [T:Org.Reddragonit.BpmEngine.OnFlowComplete](#Org-Reddragonit-BpmEngine-OnFlowComplete- 'T:Org.Reddragonit.BpmEngine.OnFlowComplete') | Used to replace existing process delegate specific for this instance |
| onMessageFlowCompleted | [T:Org.Reddragonit.BpmEngine.OnFlowComplete](#Org-Reddragonit-BpmEngine-OnFlowComplete- 'T:Org.Reddragonit.BpmEngine.OnFlowComplete') | Used to replace existing process delegate specific for this instance |
| onGatewayStarted | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | Used to replace existing process delegate specific for this instance |
| onGatewayCompleted | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | Used to replace existing process delegate specific for this instance |
| onGatewayError | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | Used to replace existing process delegate specific for this instance |
| onSubProcessStarted | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | Used to replace existing process delegate specific for this instance |
| onSubProcessCompleted | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | Used to replace existing process delegate specific for this instance |
| onSubProcessError | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | Used to replace existing process delegate specific for this instance |
| onStateChange | [T:Org.Reddragonit.BpmEngine.OnStateChange](#Org-Reddragonit-BpmEngine-OnStateChange- 'T:Org.Reddragonit.BpmEngine.OnStateChange') | Used to replace existing process delegate specific for this instance |
| onElementAborted | [T:Org.Reddragonit.BpmEngine.OnElementAborted](#Org-Reddragonit-BpmEngine-OnElementAborted- 'T:Org.Reddragonit.BpmEngine.OnElementAborted') | Used to replace existing process delegate specific for this instance |
| isEventStartValid | [T:Org.Reddragonit.BpmEngine.IsEventStartValid](#Org-Reddragonit-BpmEngine-IsEventStartValid- 'T:Org.Reddragonit.BpmEngine.IsEventStartValid') | Used to replace existing process delegate specific for this instance |
| isProcessStartValid | [T:Org.Reddragonit.BpmEngine.IsProcessStartValid](#Org-Reddragonit-BpmEngine-IsProcessStartValid- 'T:Org.Reddragonit.BpmEngine.IsProcessStartValid') | Used to replace existing process delegate specific for this instance |
| isFlowValid | [T:Org.Reddragonit.BpmEngine.IsFlowValid](#Org-Reddragonit-BpmEngine-IsFlowValid- 'T:Org.Reddragonit.BpmEngine.IsFlowValid') | Used to replace existing process delegate specific for this instance |
| processBusinessRuleTask | [T:Org.Reddragonit.BpmEngine.ProcessTask](#Org-Reddragonit-BpmEngine-ProcessTask- 'T:Org.Reddragonit.BpmEngine.ProcessTask') | Used to replace existing process delegate specific for this instance |
| beginManualTask | [T:Org.Reddragonit.BpmEngine.StartManualTask](#Org-Reddragonit-BpmEngine-StartManualTask- 'T:Org.Reddragonit.BpmEngine.StartManualTask') | Used to replace existing process delegate specific for this instance |
| processRecieveTask | [T:Org.Reddragonit.BpmEngine.ProcessTask](#Org-Reddragonit-BpmEngine-ProcessTask- 'T:Org.Reddragonit.BpmEngine.ProcessTask') | Used to replace existing process delegate specific for this instance |
| processScriptTask | [T:Org.Reddragonit.BpmEngine.ProcessTask](#Org-Reddragonit-BpmEngine-ProcessTask- 'T:Org.Reddragonit.BpmEngine.ProcessTask') | Used to replace existing process delegate specific for this instance |
| processSendTask | [T:Org.Reddragonit.BpmEngine.ProcessTask](#Org-Reddragonit-BpmEngine-ProcessTask- 'T:Org.Reddragonit.BpmEngine.ProcessTask') | Used to replace existing process delegate specific for this instance |
| processServiceTask | [T:Org.Reddragonit.BpmEngine.ProcessTask](#Org-Reddragonit-BpmEngine-ProcessTask- 'T:Org.Reddragonit.BpmEngine.ProcessTask') | Used to replace existing process delegate specific for this instance |
| processTask | [T:Org.Reddragonit.BpmEngine.ProcessTask](#Org-Reddragonit-BpmEngine-ProcessTask- 'T:Org.Reddragonit.BpmEngine.ProcessTask') | Used to replace existing process delegate specific for this instance |
| beginUserTask | [T:Org.Reddragonit.BpmEngine.StartUserTask](#Org-Reddragonit-BpmEngine-StartUserTask- 'T:Org.Reddragonit.BpmEngine.StartUserTask') | Used to replace existing process delegate specific for this instance |
| stateLogLevel | [T:Org.Reddragonit.BpmEngine.LogLevels](#Org-Reddragonit-BpmEngine-LogLevels- 'T:Org.Reddragonit.BpmEngine.LogLevels') | Used to set the logging level for the process state document |


<a name="Org-Reddragonit-BpmEngine-BusinessProcess-4"></a>
### Diagram(type) `method`

##### Summary

Called to render a PNG image of the process

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [T:Org.Reddragonit.BpmEngine.ImageOuputTypes](#Org-Reddragonit-BpmEngine-ImageOuputTypes- 'T:Org.Reddragonit.BpmEngine.ImageOuputTypes') | The output image format to generate, this being jpeg,png or bmp |


<a name="Org-Reddragonit-BpmEngine-BusinessProcess-5"></a>
### BeginProcess(pars,logLine,logException,onEventStarted,onEventCompleted,onEventError,onTaskStarted,onTaskCompleted,onTaskError,onProcessStarted,onProcessCompleted,onProcessError,onSequenceFlowCompleted,onMessageFlowCompleted,onGatewayStarted,onGatewayCompleted,onGatewayError,onSubProcessStarted,onSubProcessCompleted,onSubProcessError,onStateChange,onElementAborted,isEventStartValid,isProcessStartValid,isFlowValid,processBusinessRuleTask,beginManualTask,processRecieveTask,processScriptTask,processSendTask,processServiceTask,processTask,beginUserTask,stateLogLevel,) `method`

##### Summary

Called to start and instance of the defined BusinessProcess

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| pars | [T:System.Collections.Generic.Dictionary{System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.Dictionary{System.String 'T:System.Collections.Generic.Dictionary{System.String') | The variables to start the process with |
| logLine | [T:System.Object}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object} 'T:System.Object}') | Used to replace existing process delegate specific for this instance |
| logException | [T:Org.Reddragonit.BpmEngine.LogLine](#Org-Reddragonit-BpmEngine-LogLine- 'T:Org.Reddragonit.BpmEngine.LogLine') | Used to replace existing process delegate specific for this instance |
| onEventStarted | [T:Org.Reddragonit.BpmEngine.LogException](#Org-Reddragonit-BpmEngine-LogException- 'T:Org.Reddragonit.BpmEngine.LogException') | Used to replace existing process delegate specific for this instance |
| onEventCompleted | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | Used to replace existing process delegate specific for this instance |
| onEventError | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | Used to replace existing process delegate specific for this instance |
| onTaskStarted | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | Used to replace existing process delegate specific for this instance |
| onTaskCompleted | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | Used to replace existing process delegate specific for this instance |
| onTaskError | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | Used to replace existing process delegate specific for this instance |
| onProcessStarted | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | Used to replace existing process delegate specific for this instance |
| onProcessCompleted | [T:Org.Reddragonit.BpmEngine.OnProcessEvent](#Org-Reddragonit-BpmEngine-OnProcessEvent- 'T:Org.Reddragonit.BpmEngine.OnProcessEvent') | Used to replace existing process delegate specific for this instance |
| onProcessError | [T:Org.Reddragonit.BpmEngine.OnProcessEvent](#Org-Reddragonit-BpmEngine-OnProcessEvent- 'T:Org.Reddragonit.BpmEngine.OnProcessEvent') | Used to replace existing process delegate specific for this instance |
| onSequenceFlowCompleted | [T:Org.Reddragonit.BpmEngine.OnProcessErrorEvent](#Org-Reddragonit-BpmEngine-OnProcessErrorEvent- 'T:Org.Reddragonit.BpmEngine.OnProcessErrorEvent') | Used to replace existing process delegate specific for this instance |
| onMessageFlowCompleted | [T:Org.Reddragonit.BpmEngine.OnFlowComplete](#Org-Reddragonit-BpmEngine-OnFlowComplete- 'T:Org.Reddragonit.BpmEngine.OnFlowComplete') | Used to replace existing process delegate specific for this instance |
| onGatewayStarted | [T:Org.Reddragonit.BpmEngine.OnFlowComplete](#Org-Reddragonit-BpmEngine-OnFlowComplete- 'T:Org.Reddragonit.BpmEngine.OnFlowComplete') | Used to replace existing process delegate specific for this instance |
| onGatewayCompleted | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | Used to replace existing process delegate specific for this instance |
| onGatewayError | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | Used to replace existing process delegate specific for this instance |
| onSubProcessStarted | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | Used to replace existing process delegate specific for this instance |
| onSubProcessCompleted | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | Used to replace existing process delegate specific for this instance |
| onSubProcessError | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | Used to replace existing process delegate specific for this instance |
| onStateChange | [T:Org.Reddragonit.BpmEngine.OnElementEvent](#Org-Reddragonit-BpmEngine-OnElementEvent- 'T:Org.Reddragonit.BpmEngine.OnElementEvent') | Used to replace existing process delegate specific for this instance |
| onElementAborted | [T:Org.Reddragonit.BpmEngine.OnStateChange](#Org-Reddragonit-BpmEngine-OnStateChange- 'T:Org.Reddragonit.BpmEngine.OnStateChange') | Used to replace existing process delegate specific for this instance |
| isEventStartValid | [T:Org.Reddragonit.BpmEngine.OnElementAborted](#Org-Reddragonit-BpmEngine-OnElementAborted- 'T:Org.Reddragonit.BpmEngine.OnElementAborted') | Used to replace existing process delegate specific for this instance |
| isProcessStartValid | [T:Org.Reddragonit.BpmEngine.IsEventStartValid](#Org-Reddragonit-BpmEngine-IsEventStartValid- 'T:Org.Reddragonit.BpmEngine.IsEventStartValid') | Used to replace existing process delegate specific for this instance |
| isFlowValid | [T:Org.Reddragonit.BpmEngine.IsProcessStartValid](#Org-Reddragonit-BpmEngine-IsProcessStartValid- 'T:Org.Reddragonit.BpmEngine.IsProcessStartValid') | Used to replace existing process delegate specific for this instance |
| processBusinessRuleTask | [T:Org.Reddragonit.BpmEngine.IsFlowValid](#Org-Reddragonit-BpmEngine-IsFlowValid- 'T:Org.Reddragonit.BpmEngine.IsFlowValid') | Used to replace existing process delegate specific for this instance |
| beginManualTask | [T:Org.Reddragonit.BpmEngine.ProcessTask](#Org-Reddragonit-BpmEngine-ProcessTask- 'T:Org.Reddragonit.BpmEngine.ProcessTask') | Used to replace existing process delegate specific for this instance |
| processRecieveTask | [T:Org.Reddragonit.BpmEngine.StartManualTask](#Org-Reddragonit-BpmEngine-StartManualTask- 'T:Org.Reddragonit.BpmEngine.StartManualTask') | Used to replace existing process delegate specific for this instance |
| processScriptTask | [T:Org.Reddragonit.BpmEngine.ProcessTask](#Org-Reddragonit-BpmEngine-ProcessTask- 'T:Org.Reddragonit.BpmEngine.ProcessTask') | Used to replace existing process delegate specific for this instance |
| processSendTask | [T:Org.Reddragonit.BpmEngine.ProcessTask](#Org-Reddragonit-BpmEngine-ProcessTask- 'T:Org.Reddragonit.BpmEngine.ProcessTask') | Used to replace existing process delegate specific for this instance |
| processServiceTask | [T:Org.Reddragonit.BpmEngine.ProcessTask](#Org-Reddragonit-BpmEngine-ProcessTask- 'T:Org.Reddragonit.BpmEngine.ProcessTask') | Used to replace existing process delegate specific for this instance |
| processTask | [T:Org.Reddragonit.BpmEngine.ProcessTask](#Org-Reddragonit-BpmEngine-ProcessTask- 'T:Org.Reddragonit.BpmEngine.ProcessTask') | Used to replace existing process delegate specific for this instance |
| beginUserTask | [T:Org.Reddragonit.BpmEngine.ProcessTask](#Org-Reddragonit-BpmEngine-ProcessTask- 'T:Org.Reddragonit.BpmEngine.ProcessTask') | Used to replace existing process delegate specific for this instance |
| stateLogLevel | [T:Org.Reddragonit.BpmEngine.StartUserTask](#Org-Reddragonit-BpmEngine-StartUserTask- 'T:Org.Reddragonit.BpmEngine.StartUserTask') | Used to set the logging level for the process state document |
|  | [T:Org.Reddragonit.BpmEngine.LogLevels](#Org-Reddragonit-BpmEngine-LogLevels- 'T:Org.Reddragonit.BpmEngine.LogLevels') |  |


<a name="Org-Reddragonit-BpmEngine-BusinessProcess-6"></a>
### Dispose `method`

##### Summary

Called to Dispose of the given process instance.

<a name="Org-Reddragonit-BpmEngine-BusinessProcess-7"></a>
### Equals(obj) `method`

##### Summary

Compares a given process instance to this instance to see if they are the same.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| obj | [T:System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'T:System.Object') | The Business Process instance to compare this one to. |


<a name="Org-Reddragonit-BpmEngine-BusinessProcess-8"></a>
### GetHashCode `method`

##### Summary

Returns the HashCode of the Business Process instance.

<a name="Org-Reddragonit-BpmEngine-OnElementEvent-"></a>
## OnElementEvent `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a process element has been started, completed or errored.

##### Remarks

As it is an event driven delegate, the process will continue on without waiting for the delegate to finish.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| element | [T:Org.Reddragonit.BpmEngine.Interfaces.IStepElement](#Org-Reddragonit-BpmEngine-Interfaces-IStepElement- 'T:Org.Reddragonit.BpmEngine.Interfaces.IStepElement') | The process element that is starting, has completed or has errored. |
| variables | [T:Org.Reddragonit.BpmEngine.Interfaces.IReadonlyVariables](#Org-Reddragonit-BpmEngine-Interfaces-IReadonlyVariables- 'T:Org.Reddragonit.BpmEngine.Interfaces.IReadonlyVariables') | The process variables being provided to the event when it started,completed or errored. |


##### Example

```
public void _OnElementStarted(IStepElement element,IReadonlyVariables variables){
                    Console.WriteLine("Element {0} inside process {1} has been started with the following variables:",element.id,element.Process.id);
                    foreach (string key in variables.FullKeys){
                        Console.WriteLine("\t{0}:{1}",key,variables[key]);
                    }
                }
```

<a name="Org-Reddragonit-BpmEngine-OnElementAborted-"></a>
## OnElementAborted `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a process element has been aborted.

##### Remarks

As it is an event driven delegate, the process will continue on without waiting for the delegate to finish.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| element | [T:Org.Reddragonit.BpmEngine.Interfaces.IElement](#Org-Reddragonit-BpmEngine-Interfaces-IElement- 'T:Org.Reddragonit.BpmEngine.Interfaces.IElement') | The process element that is being aborted. |
| source | [T:Org.Reddragonit.BpmEngine.Interfaces.IElement](#Org-Reddragonit-BpmEngine-Interfaces-IElement- 'T:Org.Reddragonit.BpmEngine.Interfaces.IElement') | The process element that is causing the abort. |
| variables | [T:Org.Reddragonit.BpmEngine.Interfaces.IReadonlyVariables](#Org-Reddragonit-BpmEngine-Interfaces-IReadonlyVariables- 'T:Org.Reddragonit.BpmEngine.Interfaces.IReadonlyVariables') | The process variables being provided to the event it is being aborted. |


##### Example

```
public void _OnElementAborted(IElement element,IElement source,IReadonlyVariables variables){
                    Console.WriteLine("Element {0} inside process {1} has been aborted by {2} with the following variables:",element.id,element.Process.id,source.id);
                    foreach (string key in variables.FullKeys){
                        Console.WriteLine("\t{0}:{1}",key,variables[key]);
                    }
                }
```

<a name="Org-Reddragonit-BpmEngine-OnProcessEvent-"></a>
## OnProcessEvent `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a Process has been started or completed.

##### Remarks

As it is an event driven delegate, the process will continue on without waiting for the delegate to finish.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| process | [T:Org.Reddragonit.BpmEngine.Interfaces.IElement](#Org-Reddragonit-BpmEngine-Interfaces-IElement- 'T:Org.Reddragonit.BpmEngine.Interfaces.IElement') | The Process being started or completed |
| variables | [T:Org.Reddragonit.BpmEngine.Interfaces.IReadonlyVariables](#Org-Reddragonit-BpmEngine-Interfaces-IReadonlyVariables- 'T:Org.Reddragonit.BpmEngine.Interfaces.IReadonlyVariables') | The process variables at the the time of the Process Start or Completion |


##### Example

```
public void _ProcessStarted(IElement process,IReadonlyVariables variables){
                    Console.WriteLine("Process {0} has been started with the following variables:",process.id);
                    foreach (string key in variables.FullKeys){
                        Console.WriteLine("\t{0}:{1}",key,variables[key]);
                    }
                }
```

<a name="Org-Reddragonit-BpmEngine-OnFlowComplete-"></a>
## OnFlowComplete `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a process flow has been completed.

##### Remarks

As it is an event driven delegate, the process will continue on without waiting for the delegate to finish.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| element | [T:Org.Reddragonit.BpmEngine.Interfaces.IElement](#Org-Reddragonit-BpmEngine-Interfaces-IElement- 'T:Org.Reddragonit.BpmEngine.Interfaces.IElement') | The process flow that has been completed. |
| variables | [T:Org.Reddragonit.BpmEngine.Interfaces.IReadonlyVariables](#Org-Reddragonit-BpmEngine-Interfaces-IReadonlyVariables- 'T:Org.Reddragonit.BpmEngine.Interfaces.IReadonlyVariables') | The process variables being provided to the event when it completed. |


##### Example

```
public void _OnFlowCompleted(IElement element,IReadonlyVariables variables){
                    Console.WriteLine("Flow {0} inside process {1} has been started with the following variables:",element.id,element.Process.id);
                    foreach (string key in variables.FullKeys){
                        Console.WriteLine("\t{0}:{1}",key,variables[key]);
                    }
                }
```

<a name="Org-Reddragonit-BpmEngine-OnProcessErrorEvent-"></a>
## OnProcessErrorEvent `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a Process has an Error

##### Remarks

As it is an event driven delegate, the process will continue on without waiting for the delegate to finish.  As well as the variables container will have Error set to the Exception that occured.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| process | [T:Org.Reddragonit.BpmEngine.Interfaces.IElement](#Org-Reddragonit-BpmEngine-Interfaces-IElement- 'T:Org.Reddragonit.BpmEngine.Interfaces.IElement') | The process that the error is contained in |
| sourceElement | [T:Org.Reddragonit.BpmEngine.Interfaces.IElement](#Org-Reddragonit-BpmEngine-Interfaces-IElement- 'T:Org.Reddragonit.BpmEngine.Interfaces.IElement') | The Process Element that is the source of the error |
| variables | [T:Org.Reddragonit.BpmEngine.Interfaces.IReadonlyVariables](#Org-Reddragonit-BpmEngine-Interfaces-IReadonlyVariables- 'T:Org.Reddragonit.BpmEngine.Interfaces.IReadonlyVariables') | The process variables at the time of the Error |


##### Example

```
public void _ProcessError(IElement process,IElement sourceElement, IReadonlyVariables variables){
                    Console.WriteLine("Element {0} inside process {1} had the error {2} occur with the following variables:",new object[]{sourceElement.id,process.id,variables.Error.Message});
                    foreach (string key in variables.FullKeys){
                        Console.WriteLine("\t{0}:{1}",key,variables[key]);
                    }
                }
```

<a name="Org-Reddragonit-BpmEngine-OnStateChange-"></a>
## OnStateChange `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when the Process State changes.  The state may not be usable externally without understanding its structure, however, capturing these events allows for the storage of a process state externally to be brought back in on a process restart.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stateDocument | ---- | The XML Document containing the Process State |


##### Example

```
public void _StateChange(XmlDocument stateDocument){
                    Console.WriteLine("Current Process State: \n{0}",stateDocument.OuterXML);
                }
```

<a name="Org-Reddragonit-BpmEngine-IsEventStartValid-"></a>
## IsEventStartValid `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when determining if an Event Start is valid (i.e. can this event start)

##### Remarks

This delegate is useful when adding additional elements through the extension element that are custom to your code.  It will be called with the given starting element that can be checked against additional components to decide if the start event is valid for a process.
            If valid, return true to initiate the containing process.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| Event | [T:Org.Reddragonit.BpmEngine.Interfaces.IStepElement](#Org-Reddragonit-BpmEngine-Interfaces-IStepElement- 'T:Org.Reddragonit.BpmEngine.Interfaces.IStepElement') | The Start Event that is being checked |
| variables | [T:Org.Reddragonit.BpmEngine.Interfaces.IReadonlyVariables](#Org-Reddragonit-BpmEngine-Interfaces-IReadonlyVariables- 'T:Org.Reddragonit.BpmEngine.Interfaces.IReadonlyVariables') | The process variables at the time of the check |


##### Example

XML:
            <bpmn:startEvent id="StartEvent_0ikjhwl">
             <bpmn:extensionElements>
               <DateRange start="2020-01-01 00:00:00" end="2020-12-31 11:59:59"/>
             </bpmn:extensionElements>
             <bpmn:outgoing>SequenceFlow_1kh3jxa</bpmn:outgoing>
            </bpmn:startEvent>
```
public bool _EventStartValid(IStepElement Event, IVariables variables){
                if (Event.ExtensionElement != null){
                    foreach (XmlNode xn in Event.ExtensionElement.SubNodes){
                        if (xn.NodeType == XmlNodeType.Element)
                        {
                            if (xn.Name=="DateRange"){
                                return DateTime.Now.Ticks >= DateTime.Parse(xn.Attributes["start"].Value) && DateTime.Now.Ticks <= DateTime.Parse(xn.Attributes["end"].Value);
                            }
                        }
                    }
                }
                return true;
            }
```

<a name="Org-Reddragonit-BpmEngine-IsProcessStartValid-"></a>
## IsProcessStartValid `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when determining if a Process is valid to Start

##### Remarks

This delegate is useful when adding additional elements through the extension element that are custom to your code.It will be called with the given process element that can be checked against additional components to decide if the start is valid for a process.
            If valid, return true to allow the system to continue to locate a valid start event within that process.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| process | [T:Org.Reddragonit.BpmEngine.Interfaces.IElement](#Org-Reddragonit-BpmEngine-Interfaces-IElement- 'T:Org.Reddragonit.BpmEngine.Interfaces.IElement') | The Process that is being checked |
| variables | [T:Org.Reddragonit.BpmEngine.Interfaces.IReadonlyVariables](#Org-Reddragonit-BpmEngine-Interfaces-IReadonlyVariables- 'T:Org.Reddragonit.BpmEngine.Interfaces.IReadonlyVariables') | The process variables at the time of the check |


##### Example

XML:
            <bpmn:process id="Process_1" isExecutable="false">
             ...
             <bpmn:extensionElements>
               <DateRange start="2020-01-01 00:00:00" end="2020-12-31 11:59:59"/>
             </bpmn:extensionElements>
            </bpmn:process>
```
public bool _ProcessStartValid(IElement process, IVariables variables){
                if (process.ExtensionElement != null){
                    foreach (XmlNode xn in process.ExtensionElement.SubNodes){
                        if (xn.NodeType == XmlNodeType.Element)
                        {
                            if (xn.Name=="DateRange"){
                                return DateTime.Now.Ticks >= DateTime.Parse(xn.Attributes["start"].Value) && DateTime.Now.Ticks <= DateTime.Parse(xn.Attributes["end"].Value);
                            }
                        }
                    }
                }
                return true;
            }
```

<a name="Org-Reddragonit-BpmEngine-IsFlowValid-"></a>
## IsFlowValid `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when determining if a Flow is a valid path

##### Remarks

This delegate is useful when adding additional elements through the extension element that are custom to your code.It will be called with the given flow element that can be checked against additional components to decide if the flow is a valid next step in the process.
            If valid, return true to allow the system to continue along the supplied flow.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| flow | [T:Org.Reddragonit.BpmEngine.Interfaces.ISequenceFlow](#Org-Reddragonit-BpmEngine-Interfaces-ISequenceFlow- 'T:Org.Reddragonit.BpmEngine.Interfaces.ISequenceFlow') | The process Flow that is being checked |
| variables | [T:Org.Reddragonit.BpmEngine.Interfaces.IReadonlyVariables](#Org-Reddragonit-BpmEngine-Interfaces-IReadonlyVariables- 'T:Org.Reddragonit.BpmEngine.Interfaces.IReadonlyVariables') | The process variables at the time of the check |


##### Example

XML:
            <bpmn:outgoing>SequenceFlow_1jma3bu
             <bpmn:extensionElements>
               <DateRange start="2020-01-01 00:00:00" end="2020-12-31 11:59:59"/>
             </bpmn:extensionElements>
            </bpmn:outgoing>
```
public bool _FlowValid(ISequenceFlow flow, IVariables variables){
                if (flow.ExtensionElement != null){
                    foreach (XmlNode xn in flow.ExtensionElement.SubNodes){
                        if (xn.NodeType == XmlNodeType.Element)
                        {
                            if (xn.Name=="DateRange"){
                                return DateTime.Now.Ticks >= DateTime.Parse(xn.Attributes["start"].Value) && DateTime.Now.Ticks <= DateTime.Parse(xn.Attributes["end"].Value);
                            }
                        }
                    }
                }
                return true;
            }
```

<a name="Org-Reddragonit-BpmEngine-ProcessTask-"></a>
## ProcessTask `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to process a Process Task (This can be a Business Rule, Script, Send, Service and Task)

##### Remarks

Use of the bpmn:extension element to add additional components to the Task is recommended in order to implement your own piece of functionality used in handling of a Task.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| task | [T:Org.Reddragonit.BpmEngine.Interfaces.ITask](#Org-Reddragonit-BpmEngine-Interfaces-ITask- 'T:Org.Reddragonit.BpmEngine.Interfaces.ITask') | The Task being processed |


##### Example

XML:
            <bpmn:businessRuleTask id="BusinessRule_0ikjhwl">
             <bpmn:extensionElements>
               <Analysis outputVariable="averageCost" inputs="Cost" formula="Average"/>
               <Analysis outputVariable="totalQuantity" inputs="Quantity" formula="Sum"/>
             </bpmn:extensionElements>
             <bpmn:outgoing>SequenceFlow_1kh3jxa</bpmn:outgoing>
            </bpmn:startEvent>
```
public void _ProcessBusinessRuleTask(ITask task)
                if (task.ExtensionElement != null){
                    foreach (XmlNode xn in task.ExtensionElement.SubNodes){
                        if (xn.NodeType == XmlNodeType.Element)
                        {
                            if (xn.Name=="Analysis"){
                                switch(xn.Attributes["formula"].Value){
                                    case "Average":
                                        decimal avgSum=0;
                                        decimal avgCount=0;
                                        foreach (Hashtable item in task["Items"]){
                                            if (item.ContainsKey(xn.Attributes["inputs"].Value)){
                                                avgSum+=(decimal)item[xn.Attributes["inputs"].Value];
                                                avgCount++;
                                            }
                                        }
                                        task[xn.Attriubtes["outputVariable"].Value] = avgSum/avgCount;
                                        break;
                                    case "Sum":
                                        decimal sum=0;
                                        foreach (Hashtable item in task["Items"]){
                                            if (item.ContainsKey(xn.Attributes["inputs"].Value)){
                                                sum+=(decimal)item[xn.Attributes["inputs"].Value];
                                            }
                                        }
                                        task[xn.Attriubtes["outputVariable"].Value] = sum;
                                        break;
                                }
                            }
                        }
                    }
                }
            }
```

<a name="Org-Reddragonit-BpmEngine-StartManualTask-"></a>
## StartManualTask `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to start a Manual Task

##### Remarks

Use of the bpmn:extension element to add additional components to the Task is recommended in order to implement your own piece of functionality used in handling of a Task.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| task | [T:Org.Reddragonit.BpmEngine.Interfaces.IManualTask](#Org-Reddragonit-BpmEngine-Interfaces-IManualTask- 'T:Org.Reddragonit.BpmEngine.Interfaces.IManualTask') | The Task being started |


##### Example

XML:
            <bpmn:manualTask id="ManualTask_0ikjhwl">
             <bpmn:extensionElements>
               <Question prompt="What is the answer to the life, universe and everything" answer_property="answer"/>
             </bpmn:extensionElements>
             <bpmn:outgoing>SequenceFlow_1kh3jxa</bpmn:outgoing>
            </bpmn:startEvent>
```
public void _ProcessManualTask(IManualTask task)
                if (task.ExtensionElement != null){
                    foreach (XmlNode xn in task.ExtensionElement.SubNodes){
                        if (xn.NodeType == XmlNodeType.Element)
                        {
                            if (xn.Name=="Question"){
                                Console.WriteLine(string.format("{0}?",xn.Attributes["prompt"].Value));
                                task[xn.Attributes["answer_property"].Value] = Console.ReadLine();
                            }
                        }
                    }
                }
                task.MarkComplete();
            }
```

<a name="Org-Reddragonit-BpmEngine-StartUserTask-"></a>
## StartUserTask `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to start a User Task

##### Remarks

Use of the bpmn:extension element to add additional components to the Task is recommended in order to implement your own piece of functionality used in handling of a Task.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| task | [T:Org.Reddragonit.BpmEngine.Interfaces.IUserTask](#Org-Reddragonit-BpmEngine-Interfaces-IUserTask- 'T:Org.Reddragonit.BpmEngine.Interfaces.IUserTask') | The Task being started |


##### Example

XML:
            <bpmn:userTask id="UserTask_0ikjhwl">
             <bpmn:extensionElements>
               <Question prompt="What is the answer to the life, universe and everything" answer_property="answer"/>
             </bpmn:extensionElements>
             <bpmn:outgoing>SequenceFlow_1kh3jxa</bpmn:outgoing>
            </bpmn:startEvent>
```
public void _ProcessUserTask(IUserTask task)
                if (task.ExtensionElement != null){
                    foreach (XmlNode xn in task.ExtensionElement.SubNodes){
                        if (xn.NodeType == XmlNodeType.Element)
                        {
                            if (xn.Name=="Question"){
                                Console.WriteLine(string.format("{0}?",xn.Attributes["prompt"].Value));
                                task[xn.Attributes["answer_property"].Value] = Console.ReadLine();
                                Console.WriteLine("Who Are You?");
                                task.UserID = Console.ReadLine();
                            }
                        }
                    }
                }
                task.MarkComplete();
            }
```

<a name="Org-Reddragonit-BpmEngine-LogLine-"></a>
## LogLine `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to be called when a Log Line Entry is made by a process.  This can be used to log items externally, to a file, database, or logging engine implemented outside of the library.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| callingElement | [T:Org.Reddragonit.BpmEngine.Interfaces.IElement](#Org-Reddragonit-BpmEngine-Interfaces-IElement- 'T:Org.Reddragonit.BpmEngine.Interfaces.IElement') | The Process Element Calling the Log Line (may be null) |
| assembly | [T:System.Reflection.AssemblyName](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.AssemblyName 'T:System.Reflection.AssemblyName') | The AssemblyName for the source of the line |
| fileName | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The source file name for the log entry |
| lineNumber | [T:System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'T:System.Int32') | The source line number for the log entry |
| level | [T:Org.Reddragonit.BpmEngine.LogLevels](#Org-Reddragonit-BpmEngine-LogLevels- 'T:Org.Reddragonit.BpmEngine.LogLevels') | The log level for the entry |
| timestamp | [T:System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'T:System.DateTime') | The timestamp of when the log entry occured |
| message | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The log entry |


<a name="Org-Reddragonit-BpmEngine-LogException-"></a>
## LogException `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to be called when a Log Exception is made by a process.  This can be used to log exceptions externally, to a file, database, or logging engine implemented outside of the library.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| callingElement | [T:Org.Reddragonit.BpmEngine.Interfaces.IElement](#Org-Reddragonit-BpmEngine-Interfaces-IElement- 'T:Org.Reddragonit.BpmEngine.Interfaces.IElement') | The Process Element Calling the Log Exception (may be null) |
| assembly | [T:System.Reflection.AssemblyName](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.AssemblyName 'T:System.Reflection.AssemblyName') | The AssemblyName for the source of the exception |
| fileName | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The source file name for the exception |
| lineNumber | [T:System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'T:System.Int32') | The source line number for the exception |
| timestamp | [T:System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'T:System.DateTime') | The timestamp of when the exception occured |
| exception | [T:System.Exception](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Exception 'T:System.Exception') | The exception that occured |


<a name="Org-Reddragonit-BpmEngine-LogLevels-"></a>
## LogLevels `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This enumartor is used to specify the level of logging a process will log within its state.  It is also used to specify the log level messages recieved through the log line delegate are applied to.

<a name="Org-Reddragonit-BpmEngine-LogLevels-0"></a>
### None `constants`

##### Summary

No Logging

<a name="Org-Reddragonit-BpmEngine-LogLevels-1"></a>
### Fatal `constants`

##### Summary

Fatal messages only

<a name="Org-Reddragonit-BpmEngine-LogLevels-2"></a>
### Error `constants`

##### Summary

Error and Fatal messages only

<a name="Org-Reddragonit-BpmEngine-LogLevels-3"></a>
### Info `constants`

##### Summary

Informational, Error and Fatal messages

<a name="Org-Reddragonit-BpmEngine-LogLevels-4"></a>
### Debug `constants`

##### Summary

Debug messages, this will log the most information and will log all other levels.

<a name="Org-Reddragonit-BpmEngine-ImageOuputTypes-"></a>
## ImageOuputTypes `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This enumartor is used to specify the format of the diagram image to output

<a name="Org-Reddragonit-BpmEngine-ImageOuputTypes-0"></a>
### Jpeg `constants`

##### Summary

JPEG

<a name="Org-Reddragonit-BpmEngine-ImageOuputTypes-1"></a>
### Png `constants`

##### Summary

PNG

<a name="Org-Reddragonit-BpmEngine-ImageOuputTypes-2"></a>
### Bmp `constants`

##### Summary

Bitmap

<a name="Org-Reddragonit-BpmEngine-InvalidProcessDefinitionException-"></a>
## InvalidProcessDefinitionException `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This Exception gets thrown on the loading of a Process Definition inside a BusinessProcess class when the definition is found to be invalid.

<a name="Org-Reddragonit-BpmEngine-InvalidProcessDefinitionException-0"></a>
### ProcessExceptions `property`

##### Summary

The Exception(s) thrown during the validation process.

<a name="Org-Reddragonit-BpmEngine-MissingAttributeException-"></a>
## MissingAttributeException `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This Exception is thrown when a required attribute is missing from an Element found within the definition

<a name="Org-Reddragonit-BpmEngine-InvalidAttributeValueException-"></a>
## InvalidAttributeValueException `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This Exception is thrown when an attribute value is not valid on an Element found within the definition

<a name="Org-Reddragonit-BpmEngine-InvalidElementException-"></a>
## InvalidElementException `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This Exception is thrown when an Element found within the definition is not valid

<a name="Org-Reddragonit-BpmEngine-NotSuspendedException-"></a>
## NotSuspendedException `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This Exception is thrown when a Business Process is told to Resume but is not Suspended

<a name="Org-Reddragonit-BpmEngine-Interfaces-IElement-"></a>
## IElement `type`

##### Namespace

Org.Reddragonit.BpmEngine.Interfaces

##### Summary

This interface is the parent interface for ALL process elements (which are XML nodes)

<a name="Org-Reddragonit-BpmEngine-Interfaces-IElement-0"></a>
### id `property`

##### Summary

The unique ID of the element from the process

<a name="Org-Reddragonit-BpmEngine-Interfaces-IElement-1"></a>
### SubNodes `property`

##### Summary

The child XMLNodes from the process element

<a name="Org-Reddragonit-BpmEngine-Interfaces-IElement-2"></a>
### Item `property`

##### Summary

This is called to get an attribute value from the process element

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| attributeName | [T:m(System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:m(System.String 'T:m(System.String') | The name of the attribute |


<a name="Org-Reddragonit-BpmEngine-Interfaces-IElement-3"></a>
### ExtensionElement `property`

##### Summary

The extensions element if it exists.  This element is what is used in BPMN 2.0 to house additional components outside of the definition that 
            woudl allow you to extend the definition beyond the business process diagraming and into more of a realm for building it.  Such as Script and Condition 
            elements that this library implements.

<a name="Org-Reddragonit-BpmEngine-Interfaces-IElement-4"></a>
### Debug(message) `method`

##### Summary

Called to log a debug level message

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The string message |


<a name="Org-Reddragonit-BpmEngine-Interfaces-IElement-5"></a>
### Debug(message,pars) `method`

##### Summary

Called to log a debug level message

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The string formatted message |
| pars | [T:System.Object[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object[] 'T:System.Object[]') | The arguments to be fed into a string format call agains the message |


<a name="Org-Reddragonit-BpmEngine-Interfaces-IElement-6"></a>
### Info(message) `method`

##### Summary

Called to log an info level message

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The string message |


<a name="Org-Reddragonit-BpmEngine-Interfaces-IElement-7"></a>
### Info(message,pars) `method`

##### Summary

Called to log an info level message

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The string formatted message |
| pars | [T:System.Object[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object[] 'T:System.Object[]') | The arguments to be fed into a string format call agains the message |


<a name="Org-Reddragonit-BpmEngine-Interfaces-IElement-8"></a>
### Error(message) `method`

##### Summary

Called to log an error level message

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The string message |


<a name="Org-Reddragonit-BpmEngine-Interfaces-IElement-9"></a>
### Error(message,pars) `method`

##### Summary

Called to log an error level message

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The string formatted message |
| pars | [T:System.Object[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object[] 'T:System.Object[]') | The arguments to be fed into a string format call agains the message |


<a name="Org-Reddragonit-BpmEngine-Interfaces-IElement-10"></a>
### Fatal(message) `method`

##### Summary

Called to log a fatal level message

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The string message |


<a name="Org-Reddragonit-BpmEngine-Interfaces-IElement-11"></a>
### Fatal(message,pars) `method`

##### Summary

Called to log a fatal level message

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The string formatted message |
| pars | [T:System.Object[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object[] 'T:System.Object[]') | The arguments to be fed into a string format call agains the message |


<a name="Org-Reddragonit-BpmEngine-Interfaces-IElement-12"></a>
### Exception(exception) `method`

##### Summary

Called to log an exception

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| exception | [T:System.Exception](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Exception 'T:System.Exception') | The Exception that occured |


<a name="Org-Reddragonit-BpmEngine-Interfaces-IManualTask-"></a>
## IManualTask `type`

##### Namespace

Org.Reddragonit.BpmEngine.Interfaces

##### Summary

This interface is used to define an externally accessible manual task

<a name="Org-Reddragonit-BpmEngine-Interfaces-IManualTask-0"></a>
### MarkComplete `method`

##### Summary

Called to mark that the manual task has been completed

<a name="Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-"></a>
## IProcessInstance `type`

##### Namespace

Org.Reddragonit.BpmEngine.Interfaces

##### Summary

This interface defines a running instance of a Business Process and will have its own Unique ID.  It contains its own state 
            defining the state of this instance.

<a name="Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-0"></a>
### Document `property`

##### Summary

The XML Document that was supplied to the constructor containing the BPMN 2.0 definition

<a name="Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-1"></a>
### CurrentState `property`

##### Summary

The Process State of this instance

<a name="Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-2"></a>
### StateLogLevel `property`

##### Summary

The log level to use inside the state document for logging

<a name="Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-3"></a>
### Item `property`

##### Summary

This is used to access the values of the process runtime and definition constants

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | [T:m(System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:m(System.String 'T:m(System.String') | The name of the variable |


<a name="Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-4"></a>
### Keys `property`

##### Summary

Called to obtain the names of all process runtime and definition constants

<a name="Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-5"></a>
### Resume `method`

##### Summary

Called to Resume a suspended process.  Will fail if the process is not currently suspended.

<a name="Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-6"></a>
### Diagram(outputVariables,type) `method`

##### Summary

Called to render a PNG image of the process at its current state

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| outputVariables | [T:System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'T:System.Boolean') | Set true to include outputting variables into the image |
| type | [T:Org.Reddragonit.BpmEngine.ImageOuputTypes](#Org-Reddragonit-BpmEngine-ImageOuputTypes- 'T:Org.Reddragonit.BpmEngine.ImageOuputTypes') | The image format to encode the diagram in |


<a name="Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-7"></a>
### Animate(outputVariables) `method`

##### Summary

Called to render an animated version of the process (output in GIF format).  This will animate each step of the process using the current state.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| outputVariables | [T:System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'T:System.Boolean') | Set true to output the variables into the diagram |


<a name="Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-8"></a>
### Suspend `method`

##### Summary

Called to suspend this instance

<a name="Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-9"></a>
### WaitForCompletion `method`

##### Summary

Used to lock a Thread into waiting for the process to complete

<a name="Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-10"></a>
### WaitForCompletion(millisecondsTimeout) `method`

##### Summary

Used to lock a Thread into waiting for the process to complete including a timeout

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| millisecondsTimeout | [T:System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'T:System.Int32') | The timeout for the process to complete |


<a name="Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-11"></a>
### WaitForCompletion(timeout) `method`

##### Summary

Used to lock a Thread into waiting for the process to complete including a timeout

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| timeout | [T:System.TimeSpan](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeSpan 'T:System.TimeSpan') | The timeout for the process to complete |


<a name="Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-12"></a>
### WaitForCompletion(millisecondsTimeout,exitContext) `method`

##### Summary

Used to lock a Thread into waiting for the process to complete including a timeout and exit context

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| millisecondsTimeout | [T:System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'T:System.Int32') | The timeout for the process to complete |
| exitContext | [T:System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'T:System.Boolean') | The exitContext variable |


<a name="Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-13"></a>
### WaitForCompletion(timeout,exitContext) `method`

##### Summary

Used to lock a Thread into waiting for the process to complete including a timeout and exit context

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| timeout | [T:System.TimeSpan](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeSpan 'T:System.TimeSpan') | The timeout for the process to complete |
| exitContext | [T:System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'T:System.Boolean') | The exitContext variable |


<a name="Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-14"></a>
### GetUserTask(taskID) `method`

##### Summary

Used to get an Active User Task by supplying the task ID

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| taskID | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The id of the task to load |


<a name="Org-Reddragonit-BpmEngine-Interfaces-IProcessInstance-15"></a>
### GetManualTask(taskID) `method`

##### Summary

Used to get an Active Manual Task by supplying the task ID

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| taskID | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The id of the task to load |


<a name="Org-Reddragonit-BpmEngine-Interfaces-IReadonlyVariables-"></a>
## IReadonlyVariables `type`

##### Namespace

Org.Reddragonit.BpmEngine.Interfaces

##### Summary

This interface defines a Read Only version of the process variables container.  These are using in event delegates as the process variables
            cannot be changed by events.

<a name="Org-Reddragonit-BpmEngine-Interfaces-IReadonlyVariables-0"></a>
### Item `property`

##### Summary

Called to get the value of a process variable

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | [T:m(System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:m(System.String 'T:m(System.String') | The name of the process variable |


<a name="Org-Reddragonit-BpmEngine-Interfaces-IReadonlyVariables-1"></a>
### Keys `property`

##### Summary

Called to get a list of all process variable names available

<a name="Org-Reddragonit-BpmEngine-Interfaces-IReadonlyVariables-2"></a>
### FullKeys `property`

##### Summary

Called to get a list of all process variable names available, including process definition constants and runtime constants

<a name="Org-Reddragonit-BpmEngine-Interfaces-IReadonlyVariables-3"></a>
### Error `property`

##### Summary

The error that occured, assuming this was passed to an error event delgate this will have a value

<a name="Org-Reddragonit-BpmEngine-Interfaces-ISequenceFlow-"></a>
## ISequenceFlow `type`

##### Namespace

Org.Reddragonit.BpmEngine.Interfaces

##### Summary

This interface is the extended interface for a sequence flow to provide additional properties that are beyond an IElement

<a name="Org-Reddragonit-BpmEngine-Interfaces-ISequenceFlow-0"></a>
### conditionExpression `property`

##### Summary

The Condition Expression that was attached to the sequence flow, this may be an attribute or a sub element

<a name="Org-Reddragonit-BpmEngine-Interfaces-IStepElement-"></a>
## IStepElement `type`

##### Namespace

Org.Reddragonit.BpmEngine.Interfaces

##### Summary

This interface implements Step Elements in a process.  These are elements that are containg both within a Process and a Lane and 
            have properties to access those objects.

<a name="Org-Reddragonit-BpmEngine-Interfaces-IStepElement-0"></a>
### Process `property`

##### Summary

The process containing this element

<a name="Org-Reddragonit-BpmEngine-Interfaces-IStepElement-1"></a>
### SubProcess `property`

##### Summary

The SubProcess containing this element, if the element is within a subprocess

<a name="Org-Reddragonit-BpmEngine-Interfaces-IStepElement-2"></a>
### Lane `property`

##### Summary

The Lane within the process containing this element

<a name="Org-Reddragonit-BpmEngine-Interfaces-ITask-"></a>
## ITask `type`

##### Namespace

Org.Reddragonit.BpmEngine.Interfaces

##### Summary

This interface is used to define an externall accessible task that can have extension items to allow for processing beyond the basic BPMN notation.
            All emissions from this Task if caught by a brounday event that is flagged to cancelActivity will cause this task to abort and no longer be usable.  
            In doing so it will not submit the variable changes into the process.

<a name="Org-Reddragonit-BpmEngine-Interfaces-ITask-0"></a>
### Signal(signal) `method`

##### Summary

Called to issue a signal from the task (this should be caught somewhere within the process by a Signal Recieving Element with a matching signal defined)

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| signal | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The signal to emit into the process |


<a name="Org-Reddragonit-BpmEngine-Interfaces-ITask-1"></a>
### Escalate `method`

##### Summary

Called to issue an escalation from the task (this should be caught somewhere within the process by an Escalation Reciving Element)

<a name="Org-Reddragonit-BpmEngine-Interfaces-ITask-2"></a>
### EmitMessage(message) `method`

##### Summary

Called to issue a message from the task (this should be caught somewhere within the process by a Message Recieving Element with a matching message defined)

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | The message to emit into the process |


<a name="Org-Reddragonit-BpmEngine-Interfaces-ITask-3"></a>
### EmitError(error) `method`

##### Summary

Called to issue an exception fromn the task (this should be caught somewhere within the process by an Exception Recieving Element with a matching exception definition)

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| error | [T:System.Exception](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Exception 'T:System.Exception') |  |


<a name="Org-Reddragonit-BpmEngine-Interfaces-IUserTask-"></a>
## IUserTask `type`

##### Namespace

Org.Reddragonit.BpmEngine.Interfaces

##### Summary

This interface is used to define an externally accessible User Task.

<a name="Org-Reddragonit-BpmEngine-Interfaces-IUserTask-0"></a>
### UserID `property`

##### Summary

The User ID of the user that completed the task.  This should be set before calling MarkComplete() if there is a desire
            to log the user id of the individual completing the task.

<a name="Org-Reddragonit-BpmEngine-Interfaces-IVariables-"></a>
## IVariables `type`

##### Namespace

Org.Reddragonit.BpmEngine.Interfaces

##### Summary

This interface defines a container to house the process variables and allows for editing of those variables.

<a name="Org-Reddragonit-BpmEngine-Interfaces-IVariables-0"></a>
### Item `property`

##### Summary

Called to get or set the value of a process variable

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | [T:m(System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:m(System.String 'T:m(System.String') | The name of the process variable |


<a name="Org-Reddragonit-BpmEngine-Interfaces-IVariables-1"></a>
### Keys `property`

##### Summary

Called to get a list of all process variable names available

<a name="Org-Reddragonit-BpmEngine-Interfaces-IVariables-2"></a>
### FullKeys `property`

##### Summary

Called to get a list of all process variable names available, including process definition constants and runtime constants

<a name="Org-Reddragonit-BpmEngine-sFile-"></a>
## sFile `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This structure is used to house a File associated within a process instance.  It is used to both store, encode, decode and retreive File variables inside the process state.

<a name="Org-Reddragonit-BpmEngine-sFile-4"></a>
### #ctor(name,extension) `constructor`

##### Summary

Create a new Empty File, only specifying the name and extension.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | Becomes the Name property of the File. |
| extension | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | Becomes the Extension property of the File. |


<a name="Org-Reddragonit-BpmEngine-sFile-5"></a>
### #ctor(name,extension,content) `constructor`

##### Summary

Create with new File with a given content.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | Becomes the Name property of the File. |
| extension | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | Becomes the Extension property of the File. |
| content | [T:System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'T:System.Byte[]') | Becomes the Content property of the File. |


<a name="Org-Reddragonit-BpmEngine-sFile-6"></a>
### #ctor(name,extension,contentType,content) `constructor`

##### Summary

Create with new File with a given content and Content Type.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | Becomes the Name property of the File. |
| extension | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | Becomes the Extension property of the File. |
| contentType | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | Becomes the ContentType property of the File. |
| content | [T:System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'T:System.Byte[]') | Becomes the Content property of the File. |


<a name="Org-Reddragonit-BpmEngine-sFile-0"></a>
### Name `property`

##### Summary

The name of the File.

<a name="Org-Reddragonit-BpmEngine-sFile-1"></a>
### Extension `property`

##### Summary

The extension of the File.

<a name="Org-Reddragonit-BpmEngine-sFile-2"></a>
### ContentType `property`

##### Summary

The content type tag for the File.  e.g. text/html

<a name="Org-Reddragonit-BpmEngine-sFile-3"></a>
### Content `property`

##### Summary

The binary content of the File.

<a name="Org-Reddragonit-BpmEngine-sProcessRuntimeConstant-"></a>
## sProcessRuntimeConstant `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This structure is used to specify a Process Runtime Constant.  These Constants are used as a Dynamic Constant, so a read only variable within the process that can be unique to the instance running, only a constant to that specific process instance.

<a name="Org-Reddragonit-BpmEngine-sProcessRuntimeConstant-2"></a>
### #ctor(name,value) `constructor`

##### Summary

Create a new Process Runtime Constant with the given name and value.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | [T:System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'T:System.String') | Becomes the Name property of the variable. |
| value | [T:System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'T:System.Object') | Becomes the Value property of the variable. |


<a name="Org-Reddragonit-BpmEngine-sProcessRuntimeConstant-0"></a>
### Name `property`

##### Summary

The Name of the variable.

<a name="Org-Reddragonit-BpmEngine-sProcessRuntimeConstant-1"></a>
### Value `property`

##### Summary

The Value of the variable.

