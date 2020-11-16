Welcome to BPMEngine a library designed to execute BPMN 2.0 compliant diagrams (XML Documents) and execute them in software.  The execution of a business process can be extended by creating xml elements inside of the bpmn:extensionElements item inside BPMN (which is the compliant method).  When executing a process and intercepting the tasks and elements, you can write code to access the elements inside of the item to perform appropriate steps based on the extension that has been written.

## Contents

- [BeginManualTask](#T-Org-Reddragonit-BpmEngine-BeginManualTask 'Org.Reddragonit.BpmEngine.BeginManualTask')
- [BeginUserTask](#T-Org-Reddragonit-BpmEngine-BeginUserTask 'Org.Reddragonit.BpmEngine.BeginUserTask')
- [BusinessProcess](#T-Org-Reddragonit-BpmEngine-BusinessProcess 'Org.Reddragonit.BpmEngine.BusinessProcess')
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
  - [CompleteManualTask(taskID,variables)](#M-Org-Reddragonit-BpmEngine-BusinessProcess-CompleteManualTask-System-String,Org-Reddragonit-BpmEngine-ProcessVariablesContainer- 'Org.Reddragonit.BpmEngine.BusinessProcess.CompleteManualTask(System.String,Org.Reddragonit.BpmEngine.ProcessVariablesContainer)')
  - [CompleteUserTask(taskID,variables,completedByID)](#M-Org-Reddragonit-BpmEngine-BusinessProcess-CompleteUserTask-System-String,Org-Reddragonit-BpmEngine-ProcessVariablesContainer,System-String- 'Org.Reddragonit.BpmEngine.BusinessProcess.CompleteUserTask(System.String,Org.Reddragonit.BpmEngine.ProcessVariablesContainer,System.String)')
  - [Diagram(outputVariables)](#M-Org-Reddragonit-BpmEngine-BusinessProcess-Diagram-System-Boolean- 'Org.Reddragonit.BpmEngine.BusinessProcess.Diagram(System.Boolean)')
  - [Dispose()](#M-Org-Reddragonit-BpmEngine-BusinessProcess-Dispose 'Org.Reddragonit.BpmEngine.BusinessProcess.Dispose')
  - [Equals(obj)](#M-Org-Reddragonit-BpmEngine-BusinessProcess-Equals-System-Object- 'Org.Reddragonit.BpmEngine.BusinessProcess.Equals(System.Object)')
  - [ErrorManualTask(taskID,ex)](#M-Org-Reddragonit-BpmEngine-BusinessProcess-ErrorManualTask-System-String,System-Exception- 'Org.Reddragonit.BpmEngine.BusinessProcess.ErrorManualTask(System.String,System.Exception)')
  - [ErrorUserTask(taskID,ex)](#M-Org-Reddragonit-BpmEngine-BusinessProcess-ErrorUserTask-System-String,System-Exception- 'Org.Reddragonit.BpmEngine.BusinessProcess.ErrorUserTask(System.String,System.Exception)')
  - [GetHashCode()](#M-Org-Reddragonit-BpmEngine-BusinessProcess-GetHashCode 'Org.Reddragonit.BpmEngine.BusinessProcess.GetHashCode')
  - [LoadState(doc)](#M-Org-Reddragonit-BpmEngine-BusinessProcess-LoadState-System-Xml-XmlDocument- 'Org.Reddragonit.BpmEngine.BusinessProcess.LoadState(System.Xml.XmlDocument)')
  - [LoadState(doc,autoResume)](#M-Org-Reddragonit-BpmEngine-BusinessProcess-LoadState-System-Xml-XmlDocument,System-Boolean- 'Org.Reddragonit.BpmEngine.BusinessProcess.LoadState(System.Xml.XmlDocument,System.Boolean)')
  - [Resume()](#M-Org-Reddragonit-BpmEngine-BusinessProcess-Resume 'Org.Reddragonit.BpmEngine.BusinessProcess.Resume')
  - [Suspend()](#M-Org-Reddragonit-BpmEngine-BusinessProcess-Suspend 'Org.Reddragonit.BpmEngine.BusinessProcess.Suspend')
  - [WaitForCompletion()](#M-Org-Reddragonit-BpmEngine-BusinessProcess-WaitForCompletion 'Org.Reddragonit.BpmEngine.BusinessProcess.WaitForCompletion')
  - [WaitForCompletion(millisecondsTimeout)](#M-Org-Reddragonit-BpmEngine-BusinessProcess-WaitForCompletion-System-Int32- 'Org.Reddragonit.BpmEngine.BusinessProcess.WaitForCompletion(System.Int32)')
  - [WaitForCompletion(timeout)](#M-Org-Reddragonit-BpmEngine-BusinessProcess-WaitForCompletion-System-TimeSpan- 'Org.Reddragonit.BpmEngine.BusinessProcess.WaitForCompletion(System.TimeSpan)')
  - [WaitForCompletion(millisecondsTimeout,exitContext)](#M-Org-Reddragonit-BpmEngine-BusinessProcess-WaitForCompletion-System-Int32,System-Boolean- 'Org.Reddragonit.BpmEngine.BusinessProcess.WaitForCompletion(System.Int32,System.Boolean)')
  - [WaitForCompletion(timeout,exitContext)](#M-Org-Reddragonit-BpmEngine-BusinessProcess-WaitForCompletion-System-TimeSpan,System-Boolean- 'Org.Reddragonit.BpmEngine.BusinessProcess.WaitForCompletion(System.TimeSpan,System.Boolean)')
- [CompleteManualTask](#T-Org-Reddragonit-BpmEngine-CompleteManualTask 'Org.Reddragonit.BpmEngine.CompleteManualTask')
- [CompleteUserTask](#T-Org-Reddragonit-BpmEngine-CompleteUserTask 'Org.Reddragonit.BpmEngine.CompleteUserTask')
- [ErrorManualTask](#T-Org-Reddragonit-BpmEngine-ErrorManualTask 'Org.Reddragonit.BpmEngine.ErrorManualTask')
- [ErrorUserTask](#T-Org-Reddragonit-BpmEngine-ErrorUserTask 'Org.Reddragonit.BpmEngine.ErrorUserTask')
- [GifEncoder](#T-Org-Reddragonit-BpmEngine-Drawing-GifEncoder 'Org.Reddragonit.BpmEngine.Drawing.GifEncoder')
  - [#ctor(stream)](#M-Org-Reddragonit-BpmEngine-Drawing-GifEncoder-#ctor-System-IO-Stream- 'Org.Reddragonit.BpmEngine.Drawing.GifEncoder.#ctor(System.IO.Stream)')
  - [AddFrame(img)](#M-Org-Reddragonit-BpmEngine-Drawing-GifEncoder-AddFrame-System-Drawing-Image- 'Org.Reddragonit.BpmEngine.Drawing.GifEncoder.AddFrame(System.Drawing.Image)')
- [IElement](#T-Org-Reddragonit-BpmEngine-Interfaces-IElement 'Org.Reddragonit.BpmEngine.Interfaces.IElement')
  - [ExtensionElement](#P-Org-Reddragonit-BpmEngine-Interfaces-IElement-ExtensionElement 'Org.Reddragonit.BpmEngine.Interfaces.IElement.ExtensionElement')
  - [Item](#P-Org-Reddragonit-BpmEngine-Interfaces-IElement-Item-System-String- 'Org.Reddragonit.BpmEngine.Interfaces.IElement.Item(System.String)')
  - [SubNodes](#P-Org-Reddragonit-BpmEngine-Interfaces-IElement-SubNodes 'Org.Reddragonit.BpmEngine.Interfaces.IElement.SubNodes')
  - [id](#P-Org-Reddragonit-BpmEngine-Interfaces-IElement-id 'Org.Reddragonit.BpmEngine.Interfaces.IElement.id')
- [IStepElement](#T-Org-Reddragonit-BpmEngine-Interfaces-IStepElement 'Org.Reddragonit.BpmEngine.Interfaces.IStepElement')
  - [Lane](#P-Org-Reddragonit-BpmEngine-Interfaces-IStepElement-Lane 'Org.Reddragonit.BpmEngine.Interfaces.IStepElement.Lane')
  - [Process](#P-Org-Reddragonit-BpmEngine-Interfaces-IStepElement-Process 'Org.Reddragonit.BpmEngine.Interfaces.IStepElement.Process')
- [InvalidAttributeValueException](#T-Org-Reddragonit-BpmEngine-InvalidAttributeValueException 'Org.Reddragonit.BpmEngine.InvalidAttributeValueException')
- [InvalidElementException](#T-Org-Reddragonit-BpmEngine-InvalidElementException 'Org.Reddragonit.BpmEngine.InvalidElementException')
- [InvalidProcessDefinitionException](#T-Org-Reddragonit-BpmEngine-InvalidProcessDefinitionException 'Org.Reddragonit.BpmEngine.InvalidProcessDefinitionException')
  - [ProcessExceptions](#P-Org-Reddragonit-BpmEngine-InvalidProcessDefinitionException-ProcessExceptions 'Org.Reddragonit.BpmEngine.InvalidProcessDefinitionException.ProcessExceptions')
- [IsEventStartValid](#T-Org-Reddragonit-BpmEngine-IsEventStartValid 'Org.Reddragonit.BpmEngine.IsEventStartValid')
- [IsFlowValid](#T-Org-Reddragonit-BpmEngine-IsFlowValid 'Org.Reddragonit.BpmEngine.IsFlowValid')
- [IsProcessStartValid](#T-Org-Reddragonit-BpmEngine-IsProcessStartValid 'Org.Reddragonit.BpmEngine.IsProcessStartValid')
- [LogException](#T-Org-Reddragonit-BpmEngine-LogException 'Org.Reddragonit.BpmEngine.LogException')
- [LogLevels](#T-Org-Reddragonit-BpmEngine-LogLevels 'Org.Reddragonit.BpmEngine.LogLevels')
  - [Debug](#F-Org-Reddragonit-BpmEngine-LogLevels-Debug 'Org.Reddragonit.BpmEngine.LogLevels.Debug')
  - [Error](#F-Org-Reddragonit-BpmEngine-LogLevels-Error 'Org.Reddragonit.BpmEngine.LogLevels.Error')
  - [Fatal](#F-Org-Reddragonit-BpmEngine-LogLevels-Fatal 'Org.Reddragonit.BpmEngine.LogLevels.Fatal')
  - [Info](#F-Org-Reddragonit-BpmEngine-LogLevels-Info 'Org.Reddragonit.BpmEngine.LogLevels.Info')
  - [None](#F-Org-Reddragonit-BpmEngine-LogLevels-None 'Org.Reddragonit.BpmEngine.LogLevels.None')
- [LogLine](#T-Org-Reddragonit-BpmEngine-LogLine 'Org.Reddragonit.BpmEngine.LogLine')
- [MT19937](#T-Org-Reddragonit-BpmEngine-MT19937 'Org.Reddragonit.BpmEngine.MT19937')
  - [#ctor(seed)](#M-Org-Reddragonit-BpmEngine-MT19937-#ctor-System-Int32- 'Org.Reddragonit.BpmEngine.MT19937.#ctor(System.Int32)')
  - [#ctor()](#M-Org-Reddragonit-BpmEngine-MT19937-#ctor 'Org.Reddragonit.BpmEngine.MT19937.#ctor')
  - [#ctor(initKey)](#M-Org-Reddragonit-BpmEngine-MT19937-#ctor-System-Int32[]- 'Org.Reddragonit.BpmEngine.MT19937.#ctor(System.Int32[])')
  - [GenerateUInt32()](#M-Org-Reddragonit-BpmEngine-MT19937-GenerateUInt32 'Org.Reddragonit.BpmEngine.MT19937.GenerateUInt32')
  - [Next()](#M-Org-Reddragonit-BpmEngine-MT19937-Next 'Org.Reddragonit.BpmEngine.MT19937.Next')
  - [Next(maxValue)](#M-Org-Reddragonit-BpmEngine-MT19937-Next-System-Int32- 'Org.Reddragonit.BpmEngine.MT19937.Next(System.Int32)')
  - [Next(minValue,maxValue)](#M-Org-Reddragonit-BpmEngine-MT19937-Next-System-Int32,System-Int32- 'Org.Reddragonit.BpmEngine.MT19937.Next(System.Int32,System.Int32)')
  - [NextBytes(buffer)](#M-Org-Reddragonit-BpmEngine-MT19937-NextBytes-System-Byte[]- 'Org.Reddragonit.BpmEngine.MT19937.NextBytes(System.Byte[])')
  - [NextDouble()](#M-Org-Reddragonit-BpmEngine-MT19937-NextDouble 'Org.Reddragonit.BpmEngine.MT19937.NextDouble')
  - [NextDouble(includeOne)](#M-Org-Reddragonit-BpmEngine-MT19937-NextDouble-System-Boolean- 'Org.Reddragonit.BpmEngine.MT19937.NextDouble(System.Boolean)')
  - [NextDoublePositive()](#M-Org-Reddragonit-BpmEngine-MT19937-NextDoublePositive 'Org.Reddragonit.BpmEngine.MT19937.NextDoublePositive')
  - [NextSingle()](#M-Org-Reddragonit-BpmEngine-MT19937-NextSingle 'Org.Reddragonit.BpmEngine.MT19937.NextSingle')
  - [NextSingle(includeOne)](#M-Org-Reddragonit-BpmEngine-MT19937-NextSingle-System-Boolean- 'Org.Reddragonit.BpmEngine.MT19937.NextSingle(System.Boolean)')
  - [NextSinglePositive()](#M-Org-Reddragonit-BpmEngine-MT19937-NextSinglePositive 'Org.Reddragonit.BpmEngine.MT19937.NextSinglePositive')
  - [NextUInt32()](#M-Org-Reddragonit-BpmEngine-MT19937-NextUInt32 'Org.Reddragonit.BpmEngine.MT19937.NextUInt32')
  - [NextUInt32(maxValue)](#M-Org-Reddragonit-BpmEngine-MT19937-NextUInt32-System-UInt32- 'Org.Reddragonit.BpmEngine.MT19937.NextUInt32(System.UInt32)')
  - [NextUInt32(minValue,maxValue)](#M-Org-Reddragonit-BpmEngine-MT19937-NextUInt32-System-UInt32,System-UInt32- 'Org.Reddragonit.BpmEngine.MT19937.NextUInt32(System.UInt32,System.UInt32)')
- [MissingAttributeException](#T-Org-Reddragonit-BpmEngine-MissingAttributeException 'Org.Reddragonit.BpmEngine.MissingAttributeException')
- [NotSuspendedException](#T-Org-Reddragonit-BpmEngine-NotSuspendedException 'Org.Reddragonit.BpmEngine.NotSuspendedException')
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
- [ProcessBusinessRuleTask](#T-Org-Reddragonit-BpmEngine-ProcessBusinessRuleTask 'Org.Reddragonit.BpmEngine.ProcessBusinessRuleTask')
- [ProcessRecieveTask](#T-Org-Reddragonit-BpmEngine-ProcessRecieveTask 'Org.Reddragonit.BpmEngine.ProcessRecieveTask')
- [ProcessScriptTask](#T-Org-Reddragonit-BpmEngine-ProcessScriptTask 'Org.Reddragonit.BpmEngine.ProcessScriptTask')
- [ProcessSendTask](#T-Org-Reddragonit-BpmEngine-ProcessSendTask 'Org.Reddragonit.BpmEngine.ProcessSendTask')
- [ProcessServiceTask](#T-Org-Reddragonit-BpmEngine-ProcessServiceTask 'Org.Reddragonit.BpmEngine.ProcessServiceTask')
- [ProcessTask](#T-Org-Reddragonit-BpmEngine-ProcessTask 'Org.Reddragonit.BpmEngine.ProcessTask')
- [ProcessVariablesContainer](#T-Org-Reddragonit-BpmEngine-ProcessVariablesContainer 'Org.Reddragonit.BpmEngine.ProcessVariablesContainer')
  - [#ctor()](#M-Org-Reddragonit-BpmEngine-ProcessVariablesContainer-#ctor 'Org.Reddragonit.BpmEngine.ProcessVariablesContainer.#ctor')
  - [FullKeys](#P-Org-Reddragonit-BpmEngine-ProcessVariablesContainer-FullKeys 'Org.Reddragonit.BpmEngine.ProcessVariablesContainer.FullKeys')
  - [Item](#P-Org-Reddragonit-BpmEngine-ProcessVariablesContainer-Item-System-String- 'Org.Reddragonit.BpmEngine.ProcessVariablesContainer.Item(System.String)')
  - [Keys](#P-Org-Reddragonit-BpmEngine-ProcessVariablesContainer-Keys 'Org.Reddragonit.BpmEngine.ProcessVariablesContainer.Keys')
- [ReadOnlyProcessVariablesContainer](#T-Org-Reddragonit-BpmEngine-ReadOnlyProcessVariablesContainer 'Org.Reddragonit.BpmEngine.ReadOnlyProcessVariablesContainer')
  - [Error](#P-Org-Reddragonit-BpmEngine-ReadOnlyProcessVariablesContainer-Error 'Org.Reddragonit.BpmEngine.ReadOnlyProcessVariablesContainer.Error')
  - [FullKeys](#P-Org-Reddragonit-BpmEngine-ReadOnlyProcessVariablesContainer-FullKeys 'Org.Reddragonit.BpmEngine.ReadOnlyProcessVariablesContainer.FullKeys')
  - [Item](#P-Org-Reddragonit-BpmEngine-ReadOnlyProcessVariablesContainer-Item-System-String- 'Org.Reddragonit.BpmEngine.ReadOnlyProcessVariablesContainer.Item(System.String)')
  - [Keys](#P-Org-Reddragonit-BpmEngine-ReadOnlyProcessVariablesContainer-Keys 'Org.Reddragonit.BpmEngine.ReadOnlyProcessVariablesContainer.Keys')
- [sFile](#T-Org-Reddragonit-BpmEngine-sFile 'Org.Reddragonit.BpmEngine.sFile')
  - [#ctor(name,extension)](#M-Org-Reddragonit-BpmEngine-sFile-#ctor-System-String,System-String- 'Org.Reddragonit.BpmEngine.sFile.#ctor(System.String,System.String)')
  - [#ctor(name,extension,content)](#M-Org-Reddragonit-BpmEngine-sFile-#ctor-System-String,System-String,System-Byte[]- 'Org.Reddragonit.BpmEngine.sFile.#ctor(System.String,System.String,System.Byte[])')
  - [#ctor(name,extension,contentType,content)](#M-Org-Reddragonit-BpmEngine-sFile-#ctor-System-String,System-String,System-String,System-Byte[]- 'Org.Reddragonit.BpmEngine.sFile.#ctor(System.String,System.String,System.String,System.Byte[])')
  - [Content](#P-Org-Reddragonit-BpmEngine-sFile-Content 'Org.Reddragonit.BpmEngine.sFile.Content')
  - [ContentType](#P-Org-Reddragonit-BpmEngine-sFile-ContentType 'Org.Reddragonit.BpmEngine.sFile.ContentType')
  - [Extension](#P-Org-Reddragonit-BpmEngine-sFile-Extension 'Org.Reddragonit.BpmEngine.sFile.Extension')
  - [Name](#P-Org-Reddragonit-BpmEngine-sFile-Name 'Org.Reddragonit.BpmEngine.sFile.Name')
- [sProcessRuntimeConstant](#T-Org-Reddragonit-BpmEngine-sProcessRuntimeConstant 'Org.Reddragonit.BpmEngine.sProcessRuntimeConstant')
  - [#ctor(name,value)](#M-Org-Reddragonit-BpmEngine-sProcessRuntimeConstant-#ctor-System-String,System-Object- 'Org.Reddragonit.BpmEngine.sProcessRuntimeConstant.#ctor(System.String,System.Object)')
  - [Name](#P-Org-Reddragonit-BpmEngine-sProcessRuntimeConstant-Name 'Org.Reddragonit.BpmEngine.sProcessRuntimeConstant.Name')
  - [Value](#P-Org-Reddragonit-BpmEngine-sProcessRuntimeConstant-Value 'Org.Reddragonit.BpmEngine.sProcessRuntimeConstant.Value')

<a name='T-Org-Reddragonit-BpmEngine-BeginManualTask'></a>
## BeginManualTask `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to be called when a Manual Task needs to be executed.  Here you can process additional Extension Elements that have been placed into the task.  The idea for this delegate is to allow a manual task to be completed outside the system, then using the delegates,
indicate its completion or indicate an error occured.  The process itself will suspend this path until the task has been completed.  As this type of task is defined to require manual intervention of a user, a sample code is not included because this type of task would typically mark 
something somewhere to advise a user of the task and then use the BusinessProcess.CompleteManualTask or BusinessProcess.ErrorManualTask call back in order to indicate what has happened to the task within the process.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| task | [T:Org.Reddragonit.BpmEngine.BeginManualTask](#T-T-Org-Reddragonit-BpmEngine-BeginManualTask 'T:Org.Reddragonit.BpmEngine.BeginManualTask') | The Manual Task to execute |

<a name='T-Org-Reddragonit-BpmEngine-BeginUserTask'></a>
## BeginUserTask `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to be called when a Process User Task needs to be executed.  Here you can process additional Extension Elements that have been placed into the task.  The idea for this delegate is to allow a user task to be completed outside the system, then using the delegates,
indicate its completion or indicate an error occured.  The process itself will suspend this path until the task has been completed.  As this type of task is defined to require intervention of a user, a sample code is not included because this type of task would typically mark 
something somewhere to advise a user of the task and then use the BusinessProcess.CompleteUserTask or BusinessProcess.ErrorUserTask call back in order to indicate what has happened to the task within the process.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| task | [T:Org.Reddragonit.BpmEngine.BeginUserTask](#T-T-Org-Reddragonit-BpmEngine-BeginUserTask 'T:Org.Reddragonit.BpmEngine.BeginUserTask') | The User Task to be executed |

<a name='T-Org-Reddragonit-BpmEngine-BusinessProcess'></a>
## BusinessProcess `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This class is the primary class for the library.  It implements a Business Process by constructing the object using a BPMN 2.0 compliant definition.
This is followed by assigning delegates for handling the specific process events and then starting the process.  A process can also be suspended and 
the suspended state loaded and resumed.  It can also be cloned, including the current state and delegates in order to have more than once instance 
of the given process executing.

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument-'></a>
### #ctor(doc) `constructor`

##### Summary

Creates a new instance of the BusinessProcess passing it the definition only

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| doc | [System.Xml.XmlDocument](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Xml.XmlDocument 'System.Xml.XmlDocument') | The Xml Document containing the BPMN 2.0 definition |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument,Org-Reddragonit-BpmEngine-LogLine-'></a>
### #ctor(doc,logLine) `constructor`

##### Summary

Creates a new instance of the BusinessProcess passing it the definition and LogLine delegate

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| doc | [System.Xml.XmlDocument](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Xml.XmlDocument 'System.Xml.XmlDocument') | The Xml Document containing the BPMN 2.0 definition |
| logLine | [Org.Reddragonit.BpmEngine.LogLine](#T-Org-Reddragonit-BpmEngine-LogLine 'Org.Reddragonit.BpmEngine.LogLine') | The LogLine delegate |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument,Org-Reddragonit-BpmEngine-sProcessRuntimeConstant[]-'></a>
### #ctor(doc,constants) `constructor`

##### Summary

Creates a new instance of the BusinessProcess passing it the definition and runtime constants

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| doc | [System.Xml.XmlDocument](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Xml.XmlDocument 'System.Xml.XmlDocument') | The Xml Document containing the BPMN 2.0 definition |
| constants | [Org.Reddragonit.BpmEngine.sProcessRuntimeConstant[]](#T-Org-Reddragonit-BpmEngine-sProcessRuntimeConstant[] 'Org.Reddragonit.BpmEngine.sProcessRuntimeConstant[]') | An array of runtime constants that are set for this particular instance of the process |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument,Org-Reddragonit-BpmEngine-sProcessRuntimeConstant[],Org-Reddragonit-BpmEngine-LogLine-'></a>
### #ctor(doc,constants,logLine) `constructor`

##### Summary

Creates a new instance of the BusinessProcess passing it the definition, runtime constants and the LogLine delegate

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| doc | [System.Xml.XmlDocument](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Xml.XmlDocument 'System.Xml.XmlDocument') | The Xml Document containing the BPMN 2.0 definition |
| constants | [Org.Reddragonit.BpmEngine.sProcessRuntimeConstant[]](#T-Org-Reddragonit-BpmEngine-sProcessRuntimeConstant[] 'Org.Reddragonit.BpmEngine.sProcessRuntimeConstant[]') | An array of runtime constants that are set for this particular instance of the process |
| logLine | [Org.Reddragonit.BpmEngine.LogLine](#T-Org-Reddragonit-BpmEngine-LogLine 'Org.Reddragonit.BpmEngine.LogLine') | The LogLine delegate |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument,Org-Reddragonit-BpmEngine-LogLevels-'></a>
### #ctor(doc,stateLogLevel) `constructor`

##### Summary

Creates a new instance of the BusinessProcess passing it the definition and StateLogLevel

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| doc | [System.Xml.XmlDocument](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Xml.XmlDocument 'System.Xml.XmlDocument') | The Xml Document containing the BPMN 2.0 definition |
| stateLogLevel | [Org.Reddragonit.BpmEngine.LogLevels](#T-Org-Reddragonit-BpmEngine-LogLevels 'Org.Reddragonit.BpmEngine.LogLevels') | The log level to use for logging data into the process state |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument,Org-Reddragonit-BpmEngine-LogLevels,Org-Reddragonit-BpmEngine-LogLine-'></a>
### #ctor(doc,stateLogLevel,logLine) `constructor`

##### Summary

Creates a new instance of the BusinessProcess passing it the definition, the StateLogLevel and the LogLine delegate

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| doc | [System.Xml.XmlDocument](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Xml.XmlDocument 'System.Xml.XmlDocument') | The Xml Document containing the BPMN 2.0 definition |
| stateLogLevel | [Org.Reddragonit.BpmEngine.LogLevels](#T-Org-Reddragonit-BpmEngine-LogLevels 'Org.Reddragonit.BpmEngine.LogLevels') | The log level to use for logging data into the process state |
| logLine | [Org.Reddragonit.BpmEngine.LogLine](#T-Org-Reddragonit-BpmEngine-LogLine 'Org.Reddragonit.BpmEngine.LogLine') | The LogLine delegate |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument,Org-Reddragonit-BpmEngine-LogLevels,Org-Reddragonit-BpmEngine-sProcessRuntimeConstant[]-'></a>
### #ctor(doc,stateLogLevel,constants) `constructor`

##### Summary

Creates a new instance of the BusinessProcess passing it the definition, the StateLogLevel and runtime constants

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| doc | [System.Xml.XmlDocument](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Xml.XmlDocument 'System.Xml.XmlDocument') | The Xml Document containing the BPMN 2.0 definition |
| stateLogLevel | [Org.Reddragonit.BpmEngine.LogLevels](#T-Org-Reddragonit-BpmEngine-LogLevels 'Org.Reddragonit.BpmEngine.LogLevels') | The log level to use for logging data into the process state |
| constants | [Org.Reddragonit.BpmEngine.sProcessRuntimeConstant[]](#T-Org-Reddragonit-BpmEngine-sProcessRuntimeConstant[] 'Org.Reddragonit.BpmEngine.sProcessRuntimeConstant[]') | An array of runtime constants that are set for this particular instance of the process |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-#ctor-System-Xml-XmlDocument,Org-Reddragonit-BpmEngine-LogLevels,Org-Reddragonit-BpmEngine-sProcessRuntimeConstant[],Org-Reddragonit-BpmEngine-LogLine-'></a>
### #ctor(doc,stateLogLevel,constants,logLine) `constructor`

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
### BeginManualTask `property`

##### Summary

Used to define the Begin Manual Task delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-BeginUserTask'></a>
### BeginUserTask `property`

##### Summary

Used to define the Begin User Task delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-Current'></a>
### Current `property`

##### Summary

The current Business Process inside the current thread

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-Document'></a>
### Document `property`

##### Summary

The XML Document that was supplied to the constructor containing the BPMN 2.0 definition

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-IsEventStartValid'></a>
### IsEventStartValid `property`

##### Summary

Used to define the Is Event Start Valid delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-IsFlowValid'></a>
### IsFlowValid `property`

##### Summary

Used to define the Is Flow Valid delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-IsProcessStartValid'></a>
### IsProcessStartValid `property`

##### Summary

Used to define the Is Process Start Valid delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-Item-System-String-'></a>
### Item `property`

##### Summary

This is used to access the values of the process runtime and definition constants

##### Returns

The value of the variable

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the variable |

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-Keys'></a>
### Keys `property`

##### Summary

Called to obtain the names of all process runtime and definition constants

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-LogException'></a>
### LogException `property`

##### Summary

Used to define the Log Exception delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-LogLine'></a>
### LogLine `property`

##### Summary

Used to define the Log Line delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnEventCompleted'></a>
### OnEventCompleted `property`

##### Summary

Used to define the Event Completed delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnEventError'></a>
### OnEventError `property`

##### Summary

Used to define the Event Error delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnEventStarted'></a>
### OnEventStarted `property`

##### Summary

Used to define the Event Started delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnGatewayCompleted'></a>
### OnGatewayCompleted `property`

##### Summary

Used to define the Gateway Completed delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnGatewayError'></a>
### OnGatewayError `property`

##### Summary

Used to define the Gateway Error delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnGatewayStarted'></a>
### OnGatewayStarted `property`

##### Summary

Used to define the Gateway Started delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnMessageFlowCompleted'></a>
### OnMessageFlowCompleted `property`

##### Summary

Used to define the Message Flow Complete delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnProcessCompleted'></a>
### OnProcessCompleted `property`

##### Summary

Used to define the Process Completed delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnProcessError'></a>
### OnProcessError `property`

##### Summary

Used to define the Process Error delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnProcessStarted'></a>
### OnProcessStarted `property`

##### Summary

Used to define the Process Started delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnSequenceFlowCompleted'></a>
### OnSequenceFlowCompleted `property`

##### Summary

Used to define the Sequence Flow Complete delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnStateChange'></a>
### OnStateChange `property`

##### Summary

Used to define the State Change delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnSubProcessCompleted'></a>
### OnSubProcessCompleted `property`

##### Summary

Used to define the Sub Process Completed delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnSubProcessError'></a>
### OnSubProcessError `property`

##### Summary

Used to define the Sub Process Error delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnSubProcessStarted'></a>
### OnSubProcessStarted `property`

##### Summary

Used to define the Sub Process Started delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnTaskCompleted'></a>
### OnTaskCompleted `property`

##### Summary

Used to define the Task Completed delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnTaskError'></a>
### OnTaskError `property`

##### Summary

Used to define the Task Error delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-OnTaskStarted'></a>
### OnTaskStarted `property`

##### Summary

Used to define the Task Started delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-ProcessBusinessRuleTask'></a>
### ProcessBusinessRuleTask `property`

##### Summary

Used to define the Process Business Rule Task delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-ProcessRecieveTask'></a>
### ProcessRecieveTask `property`

##### Summary

Used to define the Process Recieve Task delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-ProcessScriptTask'></a>
### ProcessScriptTask `property`

##### Summary

Used to define the Process Script Task delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-ProcessSendTask'></a>
### ProcessSendTask `property`

##### Summary

Used to define the Process Send Task delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-ProcessServiceTask'></a>
### ProcessServiceTask `property`

##### Summary

Used to define the Process Service Task delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-ProcessTask'></a>
### ProcessTask `property`

##### Summary

Used to define the Process Task delegate

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-State'></a>
### State `property`

##### Summary

The Process State of the current process

<a name='P-Org-Reddragonit-BpmEngine-BusinessProcess-StateLogLevel'></a>
### StateLogLevel `property`

##### Summary

The log level to use inside the state document for logging

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-Animate-System-Boolean-'></a>
### Animate(outputVariables) `method`

##### Summary

Called to render an animated version of the process (output in GIF format).  This will animate each step of the process using the current state.

##### Returns

a binary array of data containing the animated GIF

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| outputVariables | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Set true to output the variables into the diagram |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-BeginProcess-Org-Reddragonit-BpmEngine-ProcessVariablesContainer-'></a>
### BeginProcess(variables) `method`

##### Summary

Called to start this instance of the defined BusinessProcess

##### Returns

true if the process was successfully started

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| variables | [Org.Reddragonit.BpmEngine.ProcessVariablesContainer](#T-Org-Reddragonit-BpmEngine-ProcessVariablesContainer 'Org.Reddragonit.BpmEngine.ProcessVariablesContainer') | The variables to start the process with |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-Clone-System-Boolean,System-Boolean-'></a>
### Clone(includeState,includeDelegates) `method`

##### Summary

Called to clone a new instance of the process.  This would be used for efficincy when executing multiple instances since this will have already read and loaded the definition.

##### Returns

A new instance of the current BusinessProcess with the process defintion already loaded

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| includeState | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Set true to include the current process state |
| includeDelegates | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Set true to include all the delegates |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-CompleteManualTask-System-String,Org-Reddragonit-BpmEngine-ProcessVariablesContainer-'></a>
### CompleteManualTask(taskID,variables) `method`

##### Summary

This function is used to indicate the completion of a Manual Task within the given process instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| taskID | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The ID of the Manual Task element completed. |
| variables | [Org.Reddragonit.BpmEngine.ProcessVariablesContainer](#T-Org-Reddragonit-BpmEngine-ProcessVariablesContainer 'Org.Reddragonit.BpmEngine.ProcessVariablesContainer') | The variables associated with the completion of the task.  Supplying values here will update the given process variables for the next step, or it can remain empty if there are no changes to be made. |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-CompleteUserTask-System-String,Org-Reddragonit-BpmEngine-ProcessVariablesContainer,System-String-'></a>
### CompleteUserTask(taskID,variables,completedByID) `method`

##### Summary

This function is used to indicate the completion of a User Task within the given process instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| taskID | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The ID of the User Task element completed. |
| variables | [Org.Reddragonit.BpmEngine.ProcessVariablesContainer](#T-Org-Reddragonit-BpmEngine-ProcessVariablesContainer 'Org.Reddragonit.BpmEngine.ProcessVariablesContainer') | The variables associated with the completion of the task.  Supplying values here will update the given process variables for the next step, or it can remain empty if there are no changes to be made. |
| completedByID | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Optional to specify a User ID that will show up in the state for indicating the user that completed the task. |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-Diagram-System-Boolean-'></a>
### Diagram(outputVariables) `method`

##### Summary

Called to render a PNG image of the process at its current state

##### Returns

A Bitmap containing a rendered image of the process at its current state

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| outputVariables | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Set true to include outputting variables into the image |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-Dispose'></a>
### Dispose() `method`

##### Summary

Called to Dispose of the given process instance.

##### Parameters

This method has no parameters.

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-Equals-System-Object-'></a>
### Equals(obj) `method`

##### Summary

Compares a given process instance to this instance to see if they are the same.

##### Returns

true if they are the same, false if they are not.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| obj | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The Business Process instance to compare this one to. |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-ErrorManualTask-System-String,System-Exception-'></a>
### ErrorManualTask(taskID,ex) `method`

##### Summary

This function is used to indicate an error occured completing a Manual Task within the given process instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| taskID | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The ID of the Manual Task element that had the error. |
| ex | [System.Exception](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Exception 'System.Exception') | The error that occured on the Manual Task. |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-ErrorUserTask-System-String,System-Exception-'></a>
### ErrorUserTask(taskID,ex) `method`

##### Summary

This function is used to indicate an error occured completing a User Task within the given process instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| taskID | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The ID of the User Task element that had the error. |
| ex | [System.Exception](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Exception 'System.Exception') | The error that occured on the User Task. |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-GetHashCode'></a>
### GetHashCode() `method`

##### Summary

Returns the HashCode of the Business Process instance.

##### Returns



##### Parameters

This method has no parameters.

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-LoadState-System-Xml-XmlDocument-'></a>
### LoadState(doc) `method`

##### Summary

Called to load the process state from an XmlDocument

##### Returns

true if succeeded or false if failed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| doc | [System.Xml.XmlDocument](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Xml.XmlDocument 'System.Xml.XmlDocument') | The process state document |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-LoadState-System-Xml-XmlDocument,System-Boolean-'></a>
### LoadState(doc,autoResume) `method`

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
### Resume() `method`

##### Summary

Called to Resume a suspended process.  Will fail if the process is not currently suspended.

##### Parameters

This method has no parameters.

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-Suspend'></a>
### Suspend() `method`

##### Summary

Called to suspend a running process

##### Parameters

This method has no parameters.

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-WaitForCompletion'></a>
### WaitForCompletion() `method`

##### Summary

Used to lock a Thread into waiting for the process to complete

##### Returns

the result of calling WaitOne on the Process Complete manual reset event

##### Parameters

This method has no parameters.

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-WaitForCompletion-System-Int32-'></a>
### WaitForCompletion(millisecondsTimeout) `method`

##### Summary

Used to lock a Thread into waiting for the process to complete including a timeout

##### Returns

the result of calling WaitOne(millisecondsTimeout) on the Process Complete manual reset event

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| millisecondsTimeout | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The timeout for the process to complete |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-WaitForCompletion-System-TimeSpan-'></a>
### WaitForCompletion(timeout) `method`

##### Summary

Used to lock a Thread into waiting for the process to complete including a timeout

##### Returns

the result of calling WaitOne(timeout) on the Process Complete manual reset event

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| timeout | [System.TimeSpan](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeSpan 'System.TimeSpan') | The timeout for the process to complete |

<a name='M-Org-Reddragonit-BpmEngine-BusinessProcess-WaitForCompletion-System-Int32,System-Boolean-'></a>
### WaitForCompletion(millisecondsTimeout,exitContext) `method`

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
### WaitForCompletion(timeout,exitContext) `method`

##### Summary

Used to lock a Thread into waiting for the process to complete including a timeout and exit context

##### Returns

the result of calling WaitOne(timeout,exitContext) on the Process Complete manual reset event

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| timeout | [System.TimeSpan](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeSpan 'System.TimeSpan') | The timeout for the process to complete |
| exitContext | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | The exitContext variable |

<a name='T-Org-Reddragonit-BpmEngine-CompleteManualTask'></a>
## CompleteManualTask `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is called when a Manual Task has been completed.  This is supplied by the delegate call BeginManualTask.  Alternatively, to complete a manual task, you can also call BusinessProcess.CompleteManualTask.  Either option will complete the manual task with the supplied variables
and allow the process to continue, however using the delegate means you must maintain the delegate reference for completing the task.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| taskID | [T:Org.Reddragonit.BpmEngine.CompleteManualTask](#T-T-Org-Reddragonit-BpmEngine-CompleteManualTask 'T:Org.Reddragonit.BpmEngine.CompleteManualTask') | The ID of the manual task being completed |

<a name='T-Org-Reddragonit-BpmEngine-CompleteUserTask'></a>
## CompleteUserTask `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is called when a User Task has been completed.  This is supplied by the delegate call BeginUserTask.  Alternatively, to complete a manual task, you can also call BusinessProcess.CompleteUserTask.  Either option will complete the manual task with the supplied variables
and allow the process to continue, however using the delegate means you must maintain the delegate reference for completing the task.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| taskID | [T:Org.Reddragonit.BpmEngine.CompleteUserTask](#T-T-Org-Reddragonit-BpmEngine-CompleteUserTask 'T:Org.Reddragonit.BpmEngine.CompleteUserTask') | The ID of the task completed |

<a name='T-Org-Reddragonit-BpmEngine-ErrorManualTask'></a>
## ErrorManualTask `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is called when a Manual Task has been errored.  This is supplied by the delegate call BeginManualTask.  Alternatively, to complete a manual task, you can also call BusinessProcess.ErrorManualTask.  Either option will generate an error on the manual task with the supplied Exception
and allow the process to perform whatever functionality has been setup for an error, however using the delegate means you must maintain the delegate reference for erroring the task.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| taskID | [T:Org.Reddragonit.BpmEngine.ErrorManualTask](#T-T-Org-Reddragonit-BpmEngine-ErrorManualTask 'T:Org.Reddragonit.BpmEngine.ErrorManualTask') | The ID of the manual task that had an error |

<a name='T-Org-Reddragonit-BpmEngine-ErrorUserTask'></a>
## ErrorUserTask `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is called when a User Task has an error.  This is supplied by the delegate call BeginUserTask.  Alternatively, to complete a manual task, you can also call BusinessProcess.ErrorUserTask.  Either option will generate an error on the manual task with the supplied Exception
and allow the process to perform whatever functionality has been setup for an error, however using the delegate means you must maintain the delegate reference for erroring the task.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| taskID | [T:Org.Reddragonit.BpmEngine.ErrorUserTask](#T-T-Org-Reddragonit-BpmEngine-ErrorUserTask 'T:Org.Reddragonit.BpmEngine.ErrorUserTask') | The ID of the task errored |

<a name='T-Org-Reddragonit-BpmEngine-Drawing-GifEncoder'></a>
## GifEncoder `type`

##### Namespace

Org.Reddragonit.BpmEngine.Drawing

##### Summary

Cloned from https://raw.githubusercontent.com/DataDink/Bumpkit/master/BumpKit/BumpKit/GifEncoder.cs
Encodes multiple images as an animated gif to a stream. 
ALWAYS ALWAYS ALWAYS wire this up   in a using block 
Disposing the encoder will complete the file. 
Uses default .net GIF encoding and adds animation headers.

<a name='M-Org-Reddragonit-BpmEngine-Drawing-GifEncoder-#ctor-System-IO-Stream-'></a>
### #ctor(stream) `constructor`

##### Summary

Encodes multiple images as an animated gif to a stream. 
ALWAYS ALWAYS ALWAYS wire this in a using block 
Disposing the encoder will complete the file. 
Uses default .net GIF encoding and adds animation headers.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | The stream that will be written to. |

<a name='M-Org-Reddragonit-BpmEngine-Drawing-GifEncoder-AddFrame-System-Drawing-Image-'></a>
### AddFrame(img) `method`

##### Summary

Adds a frame to this animation.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| img | [System.Drawing.Image](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Drawing.Image 'System.Drawing.Image') | The image to add |

<a name='T-Org-Reddragonit-BpmEngine-Interfaces-IElement'></a>
## IElement `type`

##### Namespace

Org.Reddragonit.BpmEngine.Interfaces

##### Summary

This interface is the parent interface for ALL process elements (which are XML nodes)

<a name='P-Org-Reddragonit-BpmEngine-Interfaces-IElement-ExtensionElement'></a>
### ExtensionElement `property`

##### Summary

The extensions element if it exists.  This element is what is used in BPMN 2.0 to house additional components outside of the definition that 
woudl allow you to extend the definition beyond the business process diagraming and into more of a realm for building it.  Such as Script and Condition 
elements that this library implements.

<a name='P-Org-Reddragonit-BpmEngine-Interfaces-IElement-Item-System-String-'></a>
### Item `property`

##### Summary

This is called to get an attribute value from the process element

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| attributeName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the attribute |

<a name='P-Org-Reddragonit-BpmEngine-Interfaces-IElement-SubNodes'></a>
### SubNodes `property`

##### Summary

The child XMLNodes from the process element

<a name='P-Org-Reddragonit-BpmEngine-Interfaces-IElement-id'></a>
### id `property`

##### Summary

The unique ID of the element from the process

<a name='T-Org-Reddragonit-BpmEngine-Interfaces-IStepElement'></a>
## IStepElement `type`

##### Namespace

Org.Reddragonit.BpmEngine.Interfaces

##### Summary

This interface implements Step Elements in a process.  These are elements that are containg both within a Process and a Lane and 
have properties to access those objects.

<a name='P-Org-Reddragonit-BpmEngine-Interfaces-IStepElement-Lane'></a>
### Lane `property`

##### Summary

The Lane within the process containing this element

<a name='P-Org-Reddragonit-BpmEngine-Interfaces-IStepElement-Process'></a>
### Process `property`

##### Summary

The process containing this element

<a name='T-Org-Reddragonit-BpmEngine-InvalidAttributeValueException'></a>
## InvalidAttributeValueException `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This Exception is thrown when an attribute value is not valid on an Element found within the definition

<a name='T-Org-Reddragonit-BpmEngine-InvalidElementException'></a>
## InvalidElementException `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This Exception is thrown when an Element found within the definition is not valid

<a name='T-Org-Reddragonit-BpmEngine-InvalidProcessDefinitionException'></a>
## InvalidProcessDefinitionException `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This Exception gets thrown on the loading of a Process Definition inside a BusinessProcess class when the definition is found to be invalid.

<a name='P-Org-Reddragonit-BpmEngine-InvalidProcessDefinitionException-ProcessExceptions'></a>
### ProcessExceptions `property`

##### Summary

The Exception(s) thrown during the validation process.

<a name='T-Org-Reddragonit-BpmEngine-IsEventStartValid'></a>
## IsEventStartValid `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when determining if an Event Start is valid (i.e. can this event start)

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| Event | [T:Org.Reddragonit.BpmEngine.IsEventStartValid](#T-T-Org-Reddragonit-BpmEngine-IsEventStartValid 'T:Org.Reddragonit.BpmEngine.IsEventStartValid') | The Start Event that is being checked |

##### Example

XML:
<bpmn:startEvent id="StartEvent_0ikjhwl">
 <bpmn:extensionElements>
   <DateRange start="2020-01-01 00:00:00" end="2020-12-31 11:59:59"/>
 </bpmn:extensionElements>
 <bpmn:outgoing>SequenceFlow_1kh3jxa</bpmn:outgoing>
</bpmn:startEvent>

public bool _EventStartValid(IStepElement Event, ProcessVariablesContainer variables){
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

##### Remarks

This delegate is useful when adding additional elements through the extension element that are custom to your code.  It will be called with the given starting element that can be checked against additional components to decide if the start event is valid for a process.
If valid, return true to initiate the containing process.

<a name='T-Org-Reddragonit-BpmEngine-IsFlowValid'></a>
## IsFlowValid `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when determining if a Flow is a valid path

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| flow | [T:Org.Reddragonit.BpmEngine.IsFlowValid](#T-T-Org-Reddragonit-BpmEngine-IsFlowValid 'T:Org.Reddragonit.BpmEngine.IsFlowValid') | The process Flow that is being checked |

##### Example

XML:
<bpmn:outgoing>SequenceFlow_1jma3bu
 <bpmn:extensionElements>
   <DateRange start="2020-01-01 00:00:00" end="2020-12-31 11:59:59"/>
 </bpmn:extensionElements>
</bpmn:outgoing>

public bool _FlowValid(IElement flow, ProcessVariablesContainer variables){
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

##### Remarks

This delegate is useful when adding additional elements through the extension element that are custom to your code.It will be called with the given flow element that can be checked against additional components to decide if the flow is a valid next step in the process.
If valid, return true to allow the system to continue along the supplied flow.

<a name='T-Org-Reddragonit-BpmEngine-IsProcessStartValid'></a>
## IsProcessStartValid `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when determining if a Process is valid to Start

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| process | [T:Org.Reddragonit.BpmEngine.IsProcessStartValid](#T-T-Org-Reddragonit-BpmEngine-IsProcessStartValid 'T:Org.Reddragonit.BpmEngine.IsProcessStartValid') | The Process that is being checked |

##### Example

XML:
<bpmn:process id="Process_1" isExecutable="false">
 ...
 <bpmn:extensionElements>
   <DateRange start="2020-01-01 00:00:00" end="2020-12-31 11:59:59"/>
 </bpmn:extensionElements>
</bpmn:process>

public bool _ProcessStartValid(IElement process, ProcessVariablesContainer variables){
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

##### Remarks

This delegate is useful when adding additional elements through the extension element that are custom to your code.It will be called with the given process element that can be checked against additional components to decide if the start is valid for a process.
If valid, return true to allow the system to continue to locate a valid start event within that process.

<a name='T-Org-Reddragonit-BpmEngine-LogException'></a>
## LogException `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to be called when a Log Exception is made by a process.  This can be used to log exceptions externally, to a file, database, or logging engine implemented outside of the library.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| assembly | [T:Org.Reddragonit.BpmEngine.LogException](#T-T-Org-Reddragonit-BpmEngine-LogException 'T:Org.Reddragonit.BpmEngine.LogException') | The AssemblyName for the source of the exception |

<a name='T-Org-Reddragonit-BpmEngine-LogLevels'></a>
## LogLevels `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This enumartor is used to specify the level of logging a process will log within its state.  It is also used to specify the log level messages recieved through the log line delegate are applied to.

<a name='F-Org-Reddragonit-BpmEngine-LogLevels-Debug'></a>
### Debug `constants`

##### Summary

Debug messages, this will log the most information and will log all other levels.

<a name='F-Org-Reddragonit-BpmEngine-LogLevels-Error'></a>
### Error `constants`

##### Summary

Error and Fatal messages only

<a name='F-Org-Reddragonit-BpmEngine-LogLevels-Fatal'></a>
### Fatal `constants`

##### Summary

Fatal messages only

<a name='F-Org-Reddragonit-BpmEngine-LogLevels-Info'></a>
### Info `constants`

##### Summary

Informational, Error and Fatal messages

<a name='F-Org-Reddragonit-BpmEngine-LogLevels-None'></a>
### None `constants`

##### Summary

No Logging

<a name='T-Org-Reddragonit-BpmEngine-LogLine'></a>
## LogLine `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to be called when a Log Line Entry is made by a process.  This can be used to log items externally, to a file, database, or logging engine implemented outside of the library.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| assembly | [T:Org.Reddragonit.BpmEngine.LogLine](#T-T-Org-Reddragonit-BpmEngine-LogLine 'T:Org.Reddragonit.BpmEngine.LogLine') | The AssemblyName for the source of the line |

<a name='T-Org-Reddragonit-BpmEngine-MT19937'></a>
## MT19937 `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

Generates pseudo-random numbers using the Mersenne Twister algorithm.

##### Remarks

See for details
on the algorithm.

<a name='M-Org-Reddragonit-BpmEngine-MT19937-#ctor-System-Int32-'></a>
### #ctor(seed) `constructor`

##### Summary

Creates a new pseudo-random number generator with a given seed.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| seed | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | A value to use as a seed. |

<a name='M-Org-Reddragonit-BpmEngine-MT19937-#ctor'></a>
### #ctor() `constructor`

##### Summary

Creates a new pseudo-random number generator with a default seed.

##### Parameters

This constructor has no parameters.

##### Remarks

`new ().` 
is used for the seed.

<a name='M-Org-Reddragonit-BpmEngine-MT19937-#ctor-System-Int32[]-'></a>
### #ctor(initKey) `constructor`

##### Summary

Creates a pseudo-random number generator initialized with the given array.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| initKey | [System.Int32[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32[] 'System.Int32[]') | The array for initializing keys. |

<a name='M-Org-Reddragonit-BpmEngine-MT19937-GenerateUInt32'></a>
### GenerateUInt32() `method`

##### Summary

Generates a new pseudo-random [UInt32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt32 'System.UInt32').

##### Returns

A pseudo-random [UInt32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt32 'System.UInt32').

##### Parameters

This method has no parameters.

<a name='M-Org-Reddragonit-BpmEngine-MT19937-Next'></a>
### Next() `method`

##### Summary

Returns the next pseudo-random [Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32').

##### Returns

A pseudo-random [Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') value.

##### Parameters

This method has no parameters.

<a name='M-Org-Reddragonit-BpmEngine-MT19937-Next-System-Int32-'></a>
### Next(maxValue) `method`

##### Summary

Returns the next pseudo-random [Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') up to `maxValue`.

##### Returns

A pseudo-random [Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') value which is at most `maxValue`.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| maxValue | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The maximum value of the pseudo-random number to create. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | When `maxValue` < 0. |

<a name='M-Org-Reddragonit-BpmEngine-MT19937-Next-System-Int32,System-Int32-'></a>
### Next(minValue,maxValue) `method`

##### Summary

Returns the next pseudo-random [Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') 
at least `minValue` 
and up to `maxValue`.

##### Returns

A pseudo-random Int32 value which is at least `minValue` and at 
most `maxValue`.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| minValue | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The minimum value of the pseudo-random number to create. |
| maxValue | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The maximum value of the pseudo-random number to create. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | If ` >= `. |

<a name='M-Org-Reddragonit-BpmEngine-MT19937-NextBytes-System-Byte[]-'></a>
### NextBytes(buffer) `method`

##### Summary

Fills a buffer with pseudo-random bytes.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| buffer | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The buffer to fill. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | If ` == `. |

<a name='M-Org-Reddragonit-BpmEngine-MT19937-NextDouble'></a>
### NextDouble() `method`

##### Summary

Returns the next pseudo-random [Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') value.

##### Returns

A pseudo-random double floating point value.

##### Parameters

This method has no parameters.

##### Remarks

There are two common ways to create a double floating point using MT19937: 
using [GenerateUInt32](#M-Org-Reddragonit-BpmEngine-MT19937-GenerateUInt32 'Org.Reddragonit.BpmEngine.MT19937.GenerateUInt32') and dividing by 0xFFFFFFFF + 1, 
or else generating two double words and shifting the first by 26 bits and 
adding the second.

In a newer measurement of the randomness of MT19937 published in the 
journal "Monte Carlo Methods and Applications, Vol. 12, No. 5-6, pp. 385 – 393 (2006)"
entitled "A Repetition Test for Pseudo-Random Number Generators",
it was found that the 32-bit version of generating a double fails at the 95% 
confidence level when measuring for expected repetitions of a particular 
number in a sequence of numbers generated by the algorithm.

Due to this, the 53-bit method is implemented here and the 32-bit method
of generating a double is not. If, for some reason,
the 32-bit method is needed, it can be generated by the following:

```
(Double)NextUInt32() / ((UInt64)UInt32.MaxValue + 1);
```

<a name='M-Org-Reddragonit-BpmEngine-MT19937-NextDouble-System-Boolean-'></a>
### NextDouble(includeOne) `method`

##### Summary

Returns a pseudo-random number greater than or equal to zero, and 
either strictly less than one, or less than or equal to one, 
depending on the value of the given parameter.

##### Returns

If `includeOne` is `true`, 
this method returns a double-precision pseudo-random number greater than 
or equal to zero, and less than or equal to one. 
If `includeOne` is `false`, this method
returns a double-precision pseudo-random number greater than or equal to zero and
strictly less than one.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| includeOne | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | If `true`, the pseudo-random number returned will be 
less than or equal to one; otherwise, the pseudo-random number returned will
be strictly less than one. |

<a name='M-Org-Reddragonit-BpmEngine-MT19937-NextDoublePositive'></a>
### NextDoublePositive() `method`

##### Summary

Returns a pseudo-random number greater than 0.0 and less than 1.0.

##### Returns

A pseudo-random number greater than 0.0 and less than 1.0.

##### Parameters

This method has no parameters.

<a name='M-Org-Reddragonit-BpmEngine-MT19937-NextSingle'></a>
### NextSingle() `method`

##### Summary

Returns a pseudo-random number between 0.0 and 1.0.

##### Returns

A single-precision floating point number greater than or equal to 0.0, 
and less than 1.0.

##### Parameters

This method has no parameters.

<a name='M-Org-Reddragonit-BpmEngine-MT19937-NextSingle-System-Boolean-'></a>
### NextSingle(includeOne) `method`

##### Summary

Returns a pseudo-random number greater than or equal to zero, and either strictly
less than one, or less than or equal to one, depending on the value of the
given boolean parameter.

##### Returns

If `includeOne` is `true`, this method returns a
single-precision pseudo-random number greater than or equal to zero, and less
than or equal to one. If `includeOne` is `false`, 
this method returns a single-precision pseudo-random number greater than or equal to zero and
strictly less than one.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| includeOne | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | If `true`, the pseudo-random number returned will be 
less than or equal to one; otherwise, the pseudo-random number returned will
be strictly less than one. |

<a name='M-Org-Reddragonit-BpmEngine-MT19937-NextSinglePositive'></a>
### NextSinglePositive() `method`

##### Summary

Returns a pseudo-random number greater than 0.0 and less than 1.0.

##### Returns

A pseudo-random number greater than 0.0 and less than 1.0.

##### Parameters

This method has no parameters.

<a name='M-Org-Reddragonit-BpmEngine-MT19937-NextUInt32'></a>
### NextUInt32() `method`

##### Summary

Returns the next pseudo-random [UInt32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt32 'System.UInt32').

##### Returns

A pseudo-random [UInt32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt32 'System.UInt32') value.

##### Parameters

This method has no parameters.

<a name='M-Org-Reddragonit-BpmEngine-MT19937-NextUInt32-System-UInt32-'></a>
### NextUInt32(maxValue) `method`

##### Summary

Returns the next pseudo-random [UInt32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt32 'System.UInt32') 
up to `maxValue`.

##### Returns

A pseudo-random [UInt32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt32 'System.UInt32') value which is at most `maxValue`.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| maxValue | [System.UInt32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt32 'System.UInt32') | The maximum value of the pseudo-random number to create. |

<a name='M-Org-Reddragonit-BpmEngine-MT19937-NextUInt32-System-UInt32,System-UInt32-'></a>
### NextUInt32(minValue,maxValue) `method`

##### Summary

Returns the next pseudo-random [UInt32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt32 'System.UInt32') at least 
`minValue` and up to `maxValue`.

##### Returns

A pseudo-random [UInt32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt32 'System.UInt32') value which is at least 
`minValue` and at most `maxValue`.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| minValue | [System.UInt32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt32 'System.UInt32') | The minimum value of the pseudo-random number to create. |
| maxValue | [System.UInt32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UInt32 'System.UInt32') | The maximum value of the pseudo-random number to create. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException') | If ` >= `. |

<a name='T-Org-Reddragonit-BpmEngine-MissingAttributeException'></a>
## MissingAttributeException `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This Exception is thrown when a required attribute is missing from an Element found within the definition

<a name='T-Org-Reddragonit-BpmEngine-NotSuspendedException'></a>
## NotSuspendedException `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This Exception is thrown when a Business Process is told to Resume but is not Suspended

<a name='T-Org-Reddragonit-BpmEngine-OnEventCompleted'></a>
## OnEventCompleted `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when an Event is completed inside a process.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| Event | [T:Org.Reddragonit.BpmEngine.OnEventCompleted](#T-T-Org-Reddragonit-BpmEngine-OnEventCompleted 'T:Org.Reddragonit.BpmEngine.OnEventCompleted') | The process Event that has completed |

##### Example

public void _EventCompleted(IStepElement Event,ReadOnlyProcessVariablesContainer variables){
        Console.WriteLine("Event {0} inside process {1} has completed with the following variables:",Event.id,Event.Process.id);
        foreach (string key in variables.FullKeys){
Console.WriteLine("\t{0}:{1}",key,variables[key]);
        }
    }

##### Remarks

As it is an event driven delegate, the process will continue on without waiting for the delegate to finish.

<a name='T-Org-Reddragonit-BpmEngine-OnEventError'></a>
## OnEventError `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when an Event has an Error

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| Event | [T:Org.Reddragonit.BpmEngine.OnEventError](#T-T-Org-Reddragonit-BpmEngine-OnEventError 'T:Org.Reddragonit.BpmEngine.OnEventError') | The process Event that is having an error |

##### Example

public void _EventError(IStepElement Event,ReadOnlyProcessVariablesContainer variables){
        Console.WriteLine("Event {0} inside process {1} had the error {2} occur with the following variables:",new object[]{Event.id,Event.Process.id,variables.Error.Message});
        foreach (string key in variables.FullKeys){
Console.WriteLine("\t{0}:{1}",key,variables[key]);
        }
    }

##### Remarks

As it is an event driven delegate, the process will continue on without waiting for the delegate to finish.  As well as the variables container will have Error set to the Exception that occured.

<a name='T-Org-Reddragonit-BpmEngine-OnEventStarted'></a>
## OnEventStarted `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when an Event is started inside process.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| Event | [T:Org.Reddragonit.BpmEngine.OnEventStarted](#T-T-Org-Reddragonit-BpmEngine-OnEventStarted 'T:Org.Reddragonit.BpmEngine.OnEventStarted') | The process Event that is starting. |

##### Example

public void _EventStarted(IStepElement Event,ReadOnlyProcessVariablesContainer variables){
        Console.WriteLine("Event {0} inside process {1} has been started with the following variables:",Event.id,Event.Process.id);
        foreach (string key in variables.FullKeys){
Console.WriteLine("\t{0}:{1}",key,variables[key]);
        }
    }

##### Remarks

As it is an event driven delegate, the process will continue on without waiting for the delegate to finish.

<a name='T-Org-Reddragonit-BpmEngine-OnGatewayCompleted'></a>
## OnGatewayCompleted `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a process Gateway is completed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| gateway | [T:Org.Reddragonit.BpmEngine.OnGatewayCompleted](#T-T-Org-Reddragonit-BpmEngine-OnGatewayCompleted 'T:Org.Reddragonit.BpmEngine.OnGatewayCompleted') | The process Gateway that completed |

##### Example

public void _GatewayCompleted(IStepElement gateway,ReadOnlyProcessVariablesContainer variables){
        Console.WriteLine("Gateway {0} inside process {1} has completed with the following variables:",gateway.id,gateway.Process.id);
        foreach (string key in variables.FullKeys){
Console.WriteLine("\t{0}:{1}",key,variables[key]);
        }
    }

##### Remarks

As it is an event driven delegate, the process will continue on without waiting for the delegate to finish.

<a name='T-Org-Reddragonit-BpmEngine-OnGatewayError'></a>
## OnGatewayError `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a process Gateway has an Error

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| gateway | [T:Org.Reddragonit.BpmEngine.OnGatewayError](#T-T-Org-Reddragonit-BpmEngine-OnGatewayError 'T:Org.Reddragonit.BpmEngine.OnGatewayError') | The process Gateway that had an error |

##### Example

public void _GatewayError(IStepElement gateway,ReadOnlyProcessVariablesContainer variables){
        Console.WriteLine("Gateway {0} inside process {1} had the error {2} occur with the following variables:",new object[]{gateway.id,gateway.Process.id,variables.Error.Message});
        foreach (string key in variables.FullKeys){
Console.WriteLine("\t{0}:{1}",key,variables[key]);
        }
    }

##### Remarks

As it is an event driven delegate, the process will continue on without waiting for the delegate to finish.  As well as the variables container will have Error set to the Exception that occured.

<a name='T-Org-Reddragonit-BpmEngine-OnGatewayStarted'></a>
## OnGatewayStarted `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a process Gateway is starting

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| gateway | [T:Org.Reddragonit.BpmEngine.OnGatewayStarted](#T-T-Org-Reddragonit-BpmEngine-OnGatewayStarted 'T:Org.Reddragonit.BpmEngine.OnGatewayStarted') | The process Gateway that was started |

##### Example

public void _GatewayStarted(IStepElement gateway,ReadOnlyProcessVariablesContainer variables){
        Console.WriteLine("Gateway {0} inside process {1} has been started with the following variables:",gateway.id,gateway.Process.id);
        foreach (string key in variables.FullKeys){
Console.WriteLine("\t{0}:{1}",key,variables[key]);
        }
    }

##### Remarks

As it is an event driven delegate, the process will continue on without waiting for the delegate to finish.

<a name='T-Org-Reddragonit-BpmEngine-OnMessageFlowCompleted'></a>
## OnMessageFlowCompleted `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a Message Flow completed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| flow | [T:Org.Reddragonit.BpmEngine.OnMessageFlowCompleted](#T-T-Org-Reddragonit-BpmEngine-OnMessageFlowCompleted 'T:Org.Reddragonit.BpmEngine.OnMessageFlowCompleted') | The process Message Flow that completed |

##### Example

public void _MessageFlowCompleted(IElement flow, ReadOnlyProcessVariablesContainer variables){
        Console.WriteLine("Message Flow {0} has been completed with the following variables:",flow.id);
        foreach (string key in variables.FullKeys){
Console.WriteLine("\t{0}:{1}",key,variables[key]);
        }
    }

##### Remarks

As it is an event driven delegate, the process will continue on without waiting for the delegate to finish.

<a name='T-Org-Reddragonit-BpmEngine-OnProcessCompleted'></a>
## OnProcessCompleted `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a Process is completed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| process | [T:Org.Reddragonit.BpmEngine.OnProcessCompleted](#T-T-Org-Reddragonit-BpmEngine-OnProcessCompleted 'T:Org.Reddragonit.BpmEngine.OnProcessCompleted') | The Process that completed |

##### Example

public void _ProcessCompleted(IElement process,ReadOnlyProcessVariablesContainer variables){
        Console.WriteLine("Process {0} has completed with the following variables:",process.id);
        foreach (string key in variables.FullKeys){
Console.WriteLine("\t{0}:{1}",key,variables[key]);
        }
    }

##### Remarks

As it is an event driven delegate, the process will continue on without waiting for the delegate to finish.

<a name='T-Org-Reddragonit-BpmEngine-OnProcessError'></a>
## OnProcessError `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a Process has an Error

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| process | [T:Org.Reddragonit.BpmEngine.OnProcessError](#T-T-Org-Reddragonit-BpmEngine-OnProcessError 'T:Org.Reddragonit.BpmEngine.OnProcessError') | The process that the error is contained in |

##### Example

public void _ProcessError(IElement process,IElement sourceElement, ReadOnlyProcessVariablesContainer variables){
        Console.WriteLine("Element {0} inside process {1} had the error {2} occur with the following variables:",new object[]{sourceElement.id,process.id,variables.Error.Message});
        foreach (string key in variables.FullKeys){
Console.WriteLine("\t{0}:{1}",key,variables[key]);
        }
    }

##### Remarks

As it is an event driven delegate, the process will continue on without waiting for the delegate to finish.  As well as the variables container will have Error set to the Exception that occured.

<a name='T-Org-Reddragonit-BpmEngine-OnProcessStarted'></a>
## OnProcessStarted `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a Process is started

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| process | [T:Org.Reddragonit.BpmEngine.OnProcessStarted](#T-T-Org-Reddragonit-BpmEngine-OnProcessStarted 'T:Org.Reddragonit.BpmEngine.OnProcessStarted') | The Process being started |

##### Example

public void _ProcessStarted(IElement process,ReadOnlyProcessVariablesContainer variables){
        Console.WriteLine("Process {0} has been started with the following variables:",process.id);
        foreach (string key in variables.FullKeys){
Console.WriteLine("\t{0}:{1}",key,variables[key]);
        }
    }

##### Remarks

As it is an event driven delegate, the process will continue on without waiting for the delegate to finish.

<a name='T-Org-Reddragonit-BpmEngine-OnSequenceFlowCompleted'></a>
## OnSequenceFlowCompleted `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a Sequence Flow completes

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| flow | [T:Org.Reddragonit.BpmEngine.OnSequenceFlowCompleted](#T-T-Org-Reddragonit-BpmEngine-OnSequenceFlowCompleted 'T:Org.Reddragonit.BpmEngine.OnSequenceFlowCompleted') | The process Sequence Flow completed |

##### Example

public void _SequenceFlowCompleted(IElement flow, ReadOnlyProcessVariablesContainer variables){
        Console.WriteLine("Sequence Flow {0} has been completed with the following variables:",flow.id);
        foreach (string key in variables.FullKeys){
Console.WriteLine("\t{0}:{1}",key,variables[key]);
        }
    }

##### Remarks

As it is an event driven delegate, the process will continue on without waiting for the delegate to finish.

<a name='T-Org-Reddragonit-BpmEngine-OnStateChange'></a>
## OnStateChange `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when the Process State changes.  The state may not be usable externally without understanding its structure, however, capturing these events allows for the storage of a process state externally to be brought back in on a process restart.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stateDocument | [T:Org.Reddragonit.BpmEngine.OnStateChange](#T-T-Org-Reddragonit-BpmEngine-OnStateChange 'T:Org.Reddragonit.BpmEngine.OnStateChange') | The XML Document containing the Process State |

##### Example

public void _StateChange(XmlDocument stateDocument){
        Console.WriteLine("Current Process State: \n{0}",stateDocument.OuterXML);
    }

<a name='T-Org-Reddragonit-BpmEngine-OnSubProcessCompleted'></a>
## OnSubProcessCompleted `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a SubProcess is completed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| SubProcess | [T:Org.Reddragonit.BpmEngine.OnSubProcessCompleted](#T-T-Org-Reddragonit-BpmEngine-OnSubProcessCompleted 'T:Org.Reddragonit.BpmEngine.OnSubProcessCompleted') | The SubProcess that completed |

##### Example

public void _SubProcessCompleted(IStepElement SubProcess,ReadOnlyProcessVariablesContainer variables){
        Console.WriteLine("Sub Process {0} inside process {1} has completed with the following variables:",SubProcess.id,SubProcess.Process.id);
        foreach (string key in variables.FullKeys){
Console.WriteLine("\t{0}:{1}",key,variables[key]);
        }
    }

##### Remarks

As it is an event driven delegate, the process will continue on without waiting for the delegate to finish.

<a name='T-Org-Reddragonit-BpmEngine-OnSubProcessError'></a>
## OnSubProcessError `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a SubProcess has an error

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| SubProcess | [T:Org.Reddragonit.BpmEngine.OnSubProcessError](#T-T-Org-Reddragonit-BpmEngine-OnSubProcessError 'T:Org.Reddragonit.BpmEngine.OnSubProcessError') | The SubProcess that had the error |

##### Example

public void _SubProcessError(IStepElement SubProcess,ReadOnlyProcessVariablesContainer variables){
        Console.WriteLine("Sub Process {0} inside process {1} had the error {2} occur with the following variables:",new object[]{SubProcess.id,SubProcess.Process.id,variables.Error.Message});
        foreach (string key in variables.FullKeys){
Console.WriteLine("\t{0}:{1}",key,variables[key]);
        }
    }

##### Remarks

As it is an event driven delegate, the process will continue on without waiting for the delegate to finish.  As well as the variables container will have Error set to the Exception that occured.

<a name='T-Org-Reddragonit-BpmEngine-OnSubProcessStarted'></a>
## OnSubProcessStarted `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a SubProcess is starting

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| SubProcess | [T:Org.Reddragonit.BpmEngine.OnSubProcessStarted](#T-T-Org-Reddragonit-BpmEngine-OnSubProcessStarted 'T:Org.Reddragonit.BpmEngine.OnSubProcessStarted') | The SubProcess that started |

##### Example

public void _SubProcessStarted(IStepElement SubProcess,ReadOnlyProcessVariablesContainer variables){
        Console.WriteLine("Sub Process {0} inside process {1} has been started with the following variables:",SubProcess.id,SubProcess.Process.id);
        foreach (string key in variables.FullKeys){
Console.WriteLine("\t{0}:{1}",key,variables[key]);
        }
    }

##### Remarks

As it is an event driven delegate, the process will continue on without waiting for the delegate to finish.

<a name='T-Org-Reddragonit-BpmEngine-OnTaskCompleted'></a>
## OnTaskCompleted `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a Task is completed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| task | [T:Org.Reddragonit.BpmEngine.OnTaskCompleted](#T-T-Org-Reddragonit-BpmEngine-OnTaskCompleted 'T:Org.Reddragonit.BpmEngine.OnTaskCompleted') | The process Task that completed |

##### Example

public void _TaskCompleted(IStepElement task,ReadOnlyProcessVariablesContainer variables){
        Console.WriteLine("Task {0} inside process {1} has completed with the following variables:",task.id,task.Process.id);
        foreach (string key in variables.FullKeys){
Console.WriteLine("\t{0}:{1}",key,variables[key]);
        }
    }

##### Remarks

As it is an event driven delegate, the process will continue on without waiting for the delegate to finish.

<a name='T-Org-Reddragonit-BpmEngine-OnTaskError'></a>
## OnTaskError `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a Task has an Error

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| task | [T:Org.Reddragonit.BpmEngine.OnTaskError](#T-T-Org-Reddragonit-BpmEngine-OnTaskError 'T:Org.Reddragonit.BpmEngine.OnTaskError') | The process Task having an error |

##### Example

public void _TaskError(IStepElement task,ReadOnlyProcessVariablesContainer variables){
        Console.WriteLine("Task {0} inside process {1} had the error {2} occur with the following variables:",new object[]{task.id,Event.task.id,variables.Error.Message});
        foreach (string key in variables.FullKeys){
Console.WriteLine("\t{0}:{1}",key,variables[key]);
        }
    }

##### Remarks

As it is an event driven delegate, the process will continue on without waiting for the delegate to finish.  As well as the variables container will have Error set to the Exception that occured.

<a name='T-Org-Reddragonit-BpmEngine-OnTaskStarted'></a>
## OnTaskStarted `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to get triggered when a Task is started

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| task | [T:Org.Reddragonit.BpmEngine.OnTaskStarted](#T-T-Org-Reddragonit-BpmEngine-OnTaskStarted 'T:Org.Reddragonit.BpmEngine.OnTaskStarted') | The process Task being started |

##### Example

public void _TaskStarted(IStepElement tasl,ReadOnlyProcessVariablesContainer variables){
        Console.WriteLine("Task {0} inside process {1} has been started with the following variables:",task.id,task.Process.id);
        foreach (string key in variables.FullKeys){
Console.WriteLine("\t{0}:{1}",key,variables[key]);
        }
    }

##### Remarks

As it is an event driven delegate, the process will continue on without waiting for the delegate to finish.

<a name='T-Org-Reddragonit-BpmEngine-ProcessBusinessRuleTask'></a>
## ProcessBusinessRuleTask `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to process a Business Rule Task

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| task | [T:Org.Reddragonit.BpmEngine.ProcessBusinessRuleTask](#T-T-Org-Reddragonit-BpmEngine-ProcessBusinessRuleTask 'T:Org.Reddragonit.BpmEngine.ProcessBusinessRuleTask') | The Business Rule Task being processed |

##### Example

XML:
<bpmn:businessRuleTask id="BusinessRule_0ikjhwl">
 <bpmn:extensionElements>
   <Analysis outputVariable="averageCost" inputs="Cost" formula="Average"/>
   <Analysis outputVariable="totalQuantity" inputs="Quantity" formula="Sum"/>
 </bpmn:extensionElements>
 <bpmn:outgoing>SequenceFlow_1kh3jxa</bpmn:outgoing>
</bpmn:startEvent>

public void _ProcessBusinessRuleTask(IStepElement task, ref ProcessVariablesContainer variables)
    if (task.ExtensionElement != null){
        foreach (XmlNode xn in task.ExtensionElement.SubNodes){
if (xn.NodeType == XmlNodeType.Element)
{
    if (xn.Name=="Analysis"){
        switch(xn.Attributes["formula"].Value){
case "Average":
    decimal avgSum=0;
    decimal avgCount=0;
    foreach (Hashtable item in variables["Items"]){
        if (item.ContainsKey(xn.Attributes["inputs"].Value)){
avgSum+=(decimal)item[xn.Attributes["inputs"].Value];
avgCount++;
        }
    }
    variables[xn.Attriubtes["outputVariable"].Value] = avgSum/avgCount;
    break;
case "Sum":
    decimal sum=0;
    foreach (Hashtable item in variables["Items"]){
        if (item.ContainsKey(xn.Attributes["inputs"].Value)){
sum+=(decimal)item[xn.Attributes["inputs"].Value];
        }
    }
    variables[xn.Attriubtes["outputVariable"].Value] = sum;
    break;
        }
    }
}
        }
    }
}

##### Remarks

Use of the bpmn:extension element to add additional components to the Business Rule Task is recommended in order to implement your own piece of functionality used in handling of a Business Rule Task.

<a name='T-Org-Reddragonit-BpmEngine-ProcessRecieveTask'></a>
## ProcessRecieveTask `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to be called when a Process Recieve Task needs to be executed.  Here you can process additional Extension Elements that have been placed into the task.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| task | [T:Org.Reddragonit.BpmEngine.ProcessRecieveTask](#T-T-Org-Reddragonit-BpmEngine-ProcessRecieveTask 'T:Org.Reddragonit.BpmEngine.ProcessRecieveTask') | The Process Recieve Task to execute |

<a name='T-Org-Reddragonit-BpmEngine-ProcessScriptTask'></a>
## ProcessScriptTask `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to be called when a Process Script Task needs to be executed.  Here you can process additional Extension Elements that have been placed into the task.  This delegate will be called after any internal script extension elements have been processed, those 
being A cSharpScript, Javascript or VBScript item.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| task | [T:Org.Reddragonit.BpmEngine.ProcessScriptTask](#T-T-Org-Reddragonit-BpmEngine-ProcessScriptTask 'T:Org.Reddragonit.BpmEngine.ProcessScriptTask') | The Process Script Task to execute |

<a name='T-Org-Reddragonit-BpmEngine-ProcessSendTask'></a>
## ProcessSendTask `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to be called when a Process Send Task needs to be executed.  Here you can process additional Extension Elements that have been placed into the task.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| task | [T:Org.Reddragonit.BpmEngine.ProcessSendTask](#T-T-Org-Reddragonit-BpmEngine-ProcessSendTask 'T:Org.Reddragonit.BpmEngine.ProcessSendTask') | The Process Send Task to execute |

<a name='T-Org-Reddragonit-BpmEngine-ProcessServiceTask'></a>
## ProcessServiceTask `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to be called when a Process Service Task needs to be executed.  Here you can process additional Extension Elements that have been placed into the task.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| task | [T:Org.Reddragonit.BpmEngine.ProcessServiceTask](#T-T-Org-Reddragonit-BpmEngine-ProcessServiceTask 'T:Org.Reddragonit.BpmEngine.ProcessServiceTask') | The Process Service Task to execute |

<a name='T-Org-Reddragonit-BpmEngine-ProcessTask'></a>
## ProcessTask `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This delegate is implemented to be called when a Process Task needs to be executed.  Here you can process additional Extension Elements that have been placed into the task.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| task | [T:Org.Reddragonit.BpmEngine.ProcessTask](#T-T-Org-Reddragonit-BpmEngine-ProcessTask 'T:Org.Reddragonit.BpmEngine.ProcessTask') | The Process Task to execute |

<a name='T-Org-Reddragonit-BpmEngine-ProcessVariablesContainer'></a>
## ProcessVariablesContainer `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This implements a container to house the process variables and allows for editing of those variables.

<a name='M-Org-Reddragonit-BpmEngine-ProcessVariablesContainer-#ctor'></a>
### #ctor() `constructor`

##### Summary

Creates a new empty instance of container to house variables

##### Parameters

This constructor has no parameters.

<a name='P-Org-Reddragonit-BpmEngine-ProcessVariablesContainer-FullKeys'></a>
### FullKeys `property`

##### Summary

Called to get a list of all process variable names available, including process definition constants and runtime constants

<a name='P-Org-Reddragonit-BpmEngine-ProcessVariablesContainer-Item-System-String-'></a>
### Item `property`

##### Summary

Called to get or set the value of a process variable

##### Returns

The value of the process variable or null if not found

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the process variable |

<a name='P-Org-Reddragonit-BpmEngine-ProcessVariablesContainer-Keys'></a>
### Keys `property`

##### Summary

Called to get a list of all process variable names available

<a name='T-Org-Reddragonit-BpmEngine-ReadOnlyProcessVariablesContainer'></a>
## ReadOnlyProcessVariablesContainer `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This class implements a Read Only version of the process variables container.  These are using in event delegates as the process variables
cannot be changed by events.

<a name='P-Org-Reddragonit-BpmEngine-ReadOnlyProcessVariablesContainer-Error'></a>
### Error `property`

##### Summary

The error that occured, assuming this was passed to an error event delgate this will have a value

<a name='P-Org-Reddragonit-BpmEngine-ReadOnlyProcessVariablesContainer-FullKeys'></a>
### FullKeys `property`

##### Summary

Called to get a list of all process variable names available, including process definition constants and runtime constants

<a name='P-Org-Reddragonit-BpmEngine-ReadOnlyProcessVariablesContainer-Item-System-String-'></a>
### Item `property`

##### Summary

Called to get the value of a process variable

##### Returns

The value of the variable or null if not found

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the process variable |

<a name='P-Org-Reddragonit-BpmEngine-ReadOnlyProcessVariablesContainer-Keys'></a>
### Keys `property`

##### Summary

Called to get a list of all process variable names available

<a name='T-Org-Reddragonit-BpmEngine-sFile'></a>
## sFile `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This structure is used to house a File associated within a process instance.  It is used to both store, encode, decode and retreive File variables inside the process state.

<a name='M-Org-Reddragonit-BpmEngine-sFile-#ctor-System-String,System-String-'></a>
### #ctor(name,extension) `constructor`

##### Summary

Create a new Empty File, only specifying the name and extension.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Becomes the Name property of the File. |
| extension | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Becomes the Extension property of the File. |

<a name='M-Org-Reddragonit-BpmEngine-sFile-#ctor-System-String,System-String,System-Byte[]-'></a>
### #ctor(name,extension,content) `constructor`

##### Summary

Create with new File with a given content.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Becomes the Name property of the File. |
| extension | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Becomes the Extension property of the File. |
| content | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | Becomes the Content property of the File. |

<a name='M-Org-Reddragonit-BpmEngine-sFile-#ctor-System-String,System-String,System-String,System-Byte[]-'></a>
### #ctor(name,extension,contentType,content) `constructor`

##### Summary

Create with new File with a given content and Content Type.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Becomes the Name property of the File. |
| extension | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Becomes the Extension property of the File. |
| contentType | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Becomes the ContentType property of the File. |
| content | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | Becomes the Content property of the File. |

<a name='P-Org-Reddragonit-BpmEngine-sFile-Content'></a>
### Content `property`

##### Summary

The binary content of the File.

<a name='P-Org-Reddragonit-BpmEngine-sFile-ContentType'></a>
### ContentType `property`

##### Summary

The content type tag for the File.  e.g. text/html

<a name='P-Org-Reddragonit-BpmEngine-sFile-Extension'></a>
### Extension `property`

##### Summary

The extension of the File.

<a name='P-Org-Reddragonit-BpmEngine-sFile-Name'></a>
### Name `property`

##### Summary

The name of the File.

<a name='T-Org-Reddragonit-BpmEngine-sProcessRuntimeConstant'></a>
## sProcessRuntimeConstant `type`

##### Namespace

Org.Reddragonit.BpmEngine

##### Summary

This structure is used to specify a Process Runtime Constant.  These Constants are used as a Dynamic Constant, so a read only variable within the process that can be unique to the instance running, only a constant to that specific process instance.

<a name='M-Org-Reddragonit-BpmEngine-sProcessRuntimeConstant-#ctor-System-String,System-Object-'></a>
### #ctor(name,value) `constructor`

##### Summary

Create a new Process Runtime Constant with the given name and value.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Becomes the Name property of the File. |
| value | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | Becomes the Value property of the File. |

<a name='P-Org-Reddragonit-BpmEngine-sProcessRuntimeConstant-Name'></a>
### Name `property`

##### Summary

The Name of the variable.

<a name='P-Org-Reddragonit-BpmEngine-sProcessRuntimeConstant-Value'></a>
### Value `property`

##### Summary

The Value of the variable.
