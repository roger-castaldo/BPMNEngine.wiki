Welcome to BPMEngine a library designed to execute BPMN 2.0 compliant diagrams (XML Documents) and execute them in software.  The execution of a business process can be extended by creating xml elements inside of the bpmn:extensionElements item inside BPMN (which is the compliant method).  When executing a process and intercepting the tasks and elements, you can write code to access the elements inside of the item to perform appropriate steps based on the extension that has been written.

#BpmEngine


##Reddragonit.BpmEngine.BusinessProcess
            
This class is the primary class for the library. It implements a Business Process by constructing the object using a BPMN 2.0 compliant definition. This is followed by assigning delegates for handling the specific process events and then starting the process. A process can also be suspended and the suspended state loaded and resumed. It can also be cloned, including the current state and delegates in order to have more than once instance of the given process executing.
        
###Properties

####Document
The XML Document that was supplied to the constructor containing the BPMN 2.0 definition
####Item(System.String)
This is used to access the values of the process runtime and definition constants The name of the variable The value of the variable
###Methods


####Constructor
Creates a new instance of the BusinessProcess passing it the definition, StateLogLevel, runtime constants and LogLine delegate
> #####Parameters
> **doc:** The Xml Document containing the BPMN 2.0 definition

> **stateLogLevel:** The log level to use for logging data into the process state

> **constants:** An array of runtime constants that are set for this particular instance of the process

> **logLine:** The LogLine delegate called to append a log line entry from the process

> **logException:** The LogException delegate called to append a logged exception from the process

> **onEventStarted:** The OnEventStarted delegate called when an event starts public void OnEventStarted(IStepElement Event, IReadonlyVariables variables);{ Console.WriteLine("Event {0} inside process {1} has been started with the following variables:",Event.id,Event.Process.id); foreach (string key in variables.FullKeys){ Console.WriteLine("\t{0}:{1}",key,variables[key]); } }

> **onEventCompleted:** The OnEventCompleted delegate called when an event completes public void OnEventCompleted(IStepElement Event, IReadonlyVariables variables){ Console.WriteLine("Event {0} inside process {1} has completed with the following variables:",Event.id,Event.Process.id); foreach (string key in variables.FullKeys){ Console.WriteLine("\t{0}:{1}",key,variables[key]); } }

> **onEventError:** The OnEventError delegate called when an Event has an error public void OnEventError(IStepElement Event, IReadonlyVariables variables){ Console.WriteLine("Event {0} inside process {1} had the error {2} occur with the following variables:",new object[]{Event.id,Event.Process.id,variables.Error.Message}); foreach (string key in variables.FullKeys){ Console.WriteLine("\t{0}:{1}",key,variables[key]); } }

> **onTaskStarted:** The OnTaskStarted delegate called when an Task starts public void OnTaskStarted(IStepElement task, IReadonlyVariables variables){ Console.WriteLine("Task {0} inside process {1} has been started with the following variables:",task.id,task.Process.id); foreach (string key in variables.FullKeys){ Console.WriteLine("\t{0}:{1}",key,variables[key]); } }

> **onTaskCompleted:** The OnTaskCompleted delegate called when an Task completes public void OnTaskCompleted(IStepElement task, IReadonlyVariables variables) Console.WriteLine("Task {0} inside process {1} has completed with the following variables:",task.id,task.Process.id); foreach (string key in variables.FullKeys){ Console.WriteLine("\t{0}:{1}",key,variables[key]); } }

> **onTaskError:** The OnTaskError delegate called when an Task has an error public void OnTaskError(IStepElement task, IReadonlyVariables variables){ Console.WriteLine("Task {0} inside process {1} had the error {2} occur with the following variables:",new object[]{task.id,Event.task.id,variables.Error.Message}); foreach (string key in variables.FullKeys){ Console.WriteLine("\t{0}:{1}",key,variables[key]); } }

> **onProcessStarted:** The OnProcessStarted delegate called when an Process starts public void OnProcessStarted(IElement process, IReadonlyVariables variables){ Console.WriteLine("Process {0} has been started with the following variables:",process.id); foreach (string key in variables.FullKeys){ Console.WriteLine("\t{0}:{1}",key,variables[key]); } }

> **onProcessCompleted:** The OnProcessCompleted delegate called when an Process completes public void OnProcessCompleted(IElement process, IReadonlyVariables variables){ Console.WriteLine("Process {0} has completed with the following variables:",process.id); foreach (string key in variables.FullKeys){ Console.WriteLine("\t{0}:{1}",key,variables[key]); } }

> **onProcessError:** The OnProcessError delegate called when an Process has an error public void OnProcessError(IElement process, IElement sourceElement, IReadonlyVariables variables){ Console.WriteLine("Element {0} inside process {1} had the error {2} occur with the following variables:",new object[]{sourceElement.id,process.id,variables.Error.Message}); foreach (string key in variables.FullKeys){ Console.WriteLine("\t{0}:{1}",key,variables[key]); } }

> **onSequenceFlowCompleted:** The OnSequenceFlowCompleted delegate called when a sequence flow completes public void OnSequenceFlowCompleted(IElement flow, IReadonlyVariables variables){ Console.WriteLine("Sequence Flow {0} has been completed with the following variables:",flow.id); foreach (string key in variables.FullKeys){ Console.WriteLine("\t{0}:{1}",key,variables[key]); } }

> **onMessageFlowCompleted:** The OnMessageFlowCompleted delegate called when a message flow completes public void OnMessageFlowCompleted(IElement flow, IReadonlyVariables variables){ Console.WriteLine("Message Flow {0} has been completed with the following variables:",flow.id); foreach (string key in variables.FullKeys){ Console.WriteLine("\t{0}:{1}",key,variables[key]); } }

> **onGatewayStarted:** The OnGatewayStarted delegate called when an Gateway starts public void OnGatewayStarted(IStepElement gateway, IReadonlyVariables variables){ Console.WriteLine("Gateway {0} inside process {1} has been started with the following variables:",gateway.id,gateway.Process.id); foreach (string key in variables.FullKeys){ Console.WriteLine("\t{0}:{1}",key,variables[key]); } }

> **onGatewayCompleted:** The OnGatewayCompleted delegate called when an Gateway completes public void OnGatewayCompleted(IStepElement gateway, IReadonlyVariables variables){ Console.WriteLine("Gateway {0} inside process {1} has completed with the following variables:",gateway.id,gateway.Process.id); foreach (string key in variables.FullKeys){ Console.WriteLine("\t{0}:{1}",key,variables[key]); } }

> **onGatewayError:** The OnGatewayError delegate called when an Gateway has an error public void OnGatewayError(IStepElement gateway, IReadonlyVariables variables){ Console.WriteLine("Gateway {0} inside process {1} had the error {2} occur with the following variables:",new object[]{gateway.id,gateway.Process.id,variables.Error.Message}); foreach (string key in variables.FullKeys){ Console.WriteLine("\t{0}:{1}",key,variables[key]); } }

> **onSubProcessStarted:** The OnSubProcessStarted delegate called when an SubProcess starts public void OnSubProcessStarted(IStepElement SubProcess, IReadonlyVariables variables){ Console.WriteLine("Sub Process {0} inside process {1} has been started with the following variables:",SubProcess.id,SubProcess.Process.id); foreach (string key in variables.FullKeys){ Console.WriteLine("\t{0}:{1}",key,variables[key]); } }

> **onSubProcessCompleted:** The OnSubProcessCompleted delegate called when an SubProcess completes public void OnSubProcessCompleted(IStepElement SubProcess, IReadonlyVariables variables){ Console.WriteLine("Sub Process {0} inside process {1} has completed with the following variables:",SubProcess.id,SubProcess.Process.id); foreach (string key in variables.FullKeys){ Console.WriteLine("\t{0}:{1}",key,variables[key]); } }

> **onSubProcessError:** The OnSubProcessError delegate called when an SubProcess has an error public void OnSubProcessError(IStepElement SubProcess, IReadonlyVariables variables){ Console.WriteLine("Sub Process {0} inside process {1} had the error {2} occur with the following variables:",new object[]{SubProcess.id,SubProcess.Process.id,variables.Error.Message}); foreach (string key in variables.FullKeys){ Console.WriteLine("\t{0}:{1}",key,variables[key]); } }

> **onStateChange:** The OnStateChange delegate called when the process state document has changed public void OnStateChange(XmlDocument stateDocument){ Console.WriteLine("Current Process State: \n{0}",stateDocument.OuterXML); }

> **onElementAborted:** The OnElementAborted delegate called when an element is aborted within the process public void OnStepAborted(IElement element, IElement source, IReadonlyVariables variables){ Console.WriteLine("Element {0} inside process {1} has been aborted by {2} with the following variables:",element.id,element.Process.id,source.id); foreach (string key in variables.FullKeys){ Console.WriteLine("\t{0}:{1}",key,variables[key]); } }

> **isEventStartValid:** The IsEventStartValid delegate called to validate if an event can start XML: <bpmn:startEvent id="StartEvent_0ikjhwl"> <bpmn:extensionElements> <DateRange start="2020-01-01 00:00:00" end="2020-12-31 11:59:59"/> </bpmn:extensionElements> <bpmn:outgoing>SequenceFlow_1kh3jxa</bpmn:outgoing> </bpmn:startEvent> public bool IsEventStartValid(IStepElement Event, IVariables variables){ if (Event.ExtensionElement != null){ foreach (XmlNode xn in Event.ExtensionElement.SubNodes){ if (xn.NodeType == XmlNodeType.Element) { if (xn.Name=="DateRange"){ return DateTime.Now.Ticks >= DateTime.Parse(xn.Attributes["start"].Value) && DateTime.Now.Ticks <= DateTime.Parse(xn.Attributes["end"].Value); } } } } return true; }

> **isProcessStartValid:** The IsProcessStartValid delegate called to validate if a process is valid to start XML: <bpmn:process id="Process_1" isExecutable="false"> ... <bpmn:extensionElements> <DateRange start="2020-01-01 00:00:00" end="2020-12-31 11:59:59"/> </bpmn:extensionElements> </bpmn:process> public bool IsProcessStartValid(IElement process, IVariables variables){ if (process.ExtensionElement != null){ foreach (XmlNode xn in process.ExtensionElement.SubNodes){ if (xn.NodeType == XmlNodeType.Element) { if (xn.Name=="DateRange"){ return DateTime.Now.Ticks >= DateTime.Parse(xn.Attributes["start"].Value) && DateTime.Now.Ticks <= DateTime.Parse(xn.Attributes["end"].Value); } } } } return true; }

> **isFlowValid:** The IsFlowValid delegate called to validate if a flow is valid to run XML: <bpmn:outgoing>SequenceFlow_1jma3bu <bpmn:extensionElements> <DateRange start="2020-01-01 00:00:00" end="2020-12-31 11:59:59"/> </bpmn:extensionElements> </bpmn:outgoing> public bool IsFlowValid(IElement flow, IVariables variables){ if (flow.ExtensionElement != null){ foreach (XmlNode xn in flow.ExtensionElement.SubNodes){ if (xn.NodeType == XmlNodeType.Element) { if (xn.Name=="DateRange"){ return DateTime.Now.Ticks >= DateTime.Parse(xn.Attributes["start"].Value) && DateTime.Now.Ticks <= DateTime.Parse(xn.Attributes["end"].Value); } } } } return true; }

> **processBusinessRuleTask:** The ProcessBusinessRuleTask delegate called to execute a Business Rule Task XML: <bpmn:businessRuleTask id="BusinessRule_0ikjhwl"> <bpmn:extensionElements> <Analysis outputVariable="averageCost" inputs="Cost" formula="Average"/> <Analysis outputVariable="totalQuantity" inputs="Quantity" formula="Sum"/> </bpmn:extensionElements> <bpmn:outgoing>SequenceFlow_1kh3jxa</bpmn:outgoing> </bpmn:startEvent> public void ProcessBusinessRuleTask(ITask task) if (task.ExtensionElement != null){ foreach (XmlNode xn in task.ExtensionElement.SubNodes){ if (xn.NodeType == XmlNodeType.Element) { if (xn.Name=="Analysis"){ switch(xn.Attributes["formula"].Value){ case "Average": decimal avgSum=0; decimal avgCount=0; foreach (Hashtable item in task["Items"]){ if (item.ContainsKey(xn.Attributes["inputs"].Value)){ avgSum+=(decimal)item[xn.Attributes["inputs"].Value]; avgCount++; } } task[xn.Attriubtes["outputVariable"].Value] = avgSum/avgCount; break; case "Sum": decimal sum=0; foreach (Hashtable item in task["Items"]){ if (item.ContainsKey(xn.Attributes["inputs"].Value)){ sum+=(decimal)item[xn.Attributes["inputs"].Value]; } } task[xn.Attriubtes["outputVariable"].Value] = sum; break; } } } } } }

> **beginManualTask:** The BeginManualTask delegate called to start a Manual Task XML: <bpmn:manualTask id="ManualTask_0ikjhwl"> <bpmn:extensionElements> <Question prompt="What is the answer to the life, universe and everything" answer_property="answer"/> </bpmn:extensionElements> <bpmn:outgoing>SequenceFlow_1kh3jxa</bpmn:outgoing> </bpmn:startEvent> public void BeginManualTask(IManualTask task) if (task.ExtensionElement != null){ foreach (XmlNode xn in task.ExtensionElement.SubNodes){ if (xn.NodeType == XmlNodeType.Element) { if (xn.Name=="Question"){ Console.WriteLine(string.format("{0}?",xn.Attributes["prompt"].Value)); task[xn.Attributes["answer_property"].Value] = Console.ReadLine(); } } } } task.MarkComplete(); }

> **processRecieveTask:** The ProcessRecieveTask delegate called to execute a Recieve Task

> **processScriptTask:** The ProcessScriptTask delegate called to execute a Script Task. This is called after any internal script extension elements have been processed.

> **processSendTask:** The ProcessSendTask delegate called to exeucte a Send Task.

> **processServiceTask:** The ProcessServiceTask delegate called to execute a Service Task

> **processTask:** The ProcessTask delegate called to execute a Task

> **beginUserTask:** The BeginUserTask delegate called to start a User Task XML: <bpmn:userTask id="UserTask_0ikjhwl"> <bpmn:extensionElements> <Question prompt="What is the answer to the life, universe and everything" answer_property="answer"/> </bpmn:extensionElements> <bpmn:outgoing>SequenceFlow_1kh3jxa</bpmn:outgoing> </bpmn:startEvent> public void BeginUserTask(IUserTask task) if (task.ExtensionElement != null){ foreach (XmlNode xn in task.ExtensionElement.SubNodes){ if (xn.NodeType == XmlNodeType.Element) { if (xn.Name=="Question"){ Console.WriteLine(string.format("{0}?",xn.Attributes["prompt"].Value)); task[xn.Attributes["answer_property"].Value] = Console.ReadLine(); Console.WriteLine("Who Are You?"); task.UserID = Console.ReadLine(); } } } } task.MarkComplete(); }


####LoadState(System.Xml.XmlDocument,System.Boolean,Org.Reddragonit.BpmEngine.LogLine,Org.Reddragonit.BpmEngine.LogException,Org.Reddragonit.BpmEngine.OnElementEvent,Org.Reddragonit.BpmEngine.OnElementEvent,Org.Reddragonit.BpmEngine.OnElementEvent,Org.Reddragonit.BpmEngine.OnElementEvent,Org.Reddragonit.BpmEngine.OnElementEvent,Org.Reddragonit.BpmEngine.OnElementEvent,Org.Reddragonit.BpmEngine.OnProcessEvent,Org.Reddragonit.BpmEngine.OnProcessEvent,Org.Reddragonit.BpmEngine.OnProcessErrorEvent,Org.Reddragonit.BpmEngine.OnFlowComplete,Org.Reddragonit.BpmEngine.OnFlowComplete,Org.Reddragonit.BpmEngine.OnElementEvent,Org.Reddragonit.BpmEngine.OnElementEvent,Org.Reddragonit.BpmEngine.OnElementEvent,Org.Reddragonit.BpmEngine.OnElementEvent,Org.Reddragonit.BpmEngine.OnElementEvent,Org.Reddragonit.BpmEngine.OnElementEvent,Org.Reddragonit.BpmEngine.OnStateChange,Org.Reddragonit.BpmEngine.OnElementAborted,Org.Reddragonit.BpmEngine.IsEventStartValid,Org.Reddragonit.BpmEngine.IsProcessStartValid,Org.Reddragonit.BpmEngine.IsFlowValid,Org.Reddragonit.BpmEngine.ProcessTask,Org.Reddragonit.BpmEngine.StartManualTask,Org.Reddragonit.BpmEngine.ProcessTask,Org.Reddragonit.BpmEngine.ProcessTask,Org.Reddragonit.BpmEngine.ProcessTask,Org.Reddragonit.BpmEngine.ProcessTask,Org.Reddragonit.BpmEngine.ProcessTask,Org.Reddragonit.BpmEngine.StartUserTask,Org.Reddragonit.BpmEngine.LogLevels)
Called to load a Process Instance from a stored State Document
> #####Parameters
> **doc:** The process state document

> **autoResume:** set true if the process was suspended and needs to resume once loaded

> **logLine:** Used to replace existing process delegate specific for this instance

> **logException:** Used to replace existing process delegate specific for this instance

> **onEventStarted:** Used to replace existing process delegate specific for this instance

> **onEventCompleted:** Used to replace existing process delegate specific for this instance

> **onEventError:** Used to replace existing process delegate specific for this instance

> **onTaskStarted:** Used to replace existing process delegate specific for this instance

> **onTaskCompleted:** Used to replace existing process delegate specific for this instance

> **onTaskError:** Used to replace existing process delegate specific for this instance

> **onProcessStarted:** Used to replace existing process delegate specific for this instance

> **onProcessCompleted:** Used to replace existing process delegate specific for this instance

> **onProcessError:** Used to replace existing process delegate specific for this instance

> **onSequenceFlowCompleted:** Used to replace existing process delegate specific for this instance

> **onMessageFlowCompleted:** Used to replace existing process delegate specific for this instance

> **onGatewayStarted:** Used to replace existing process delegate specific for this instance

> **onGatewayCompleted:** Used to replace existing process delegate specific for this instance

> **onGatewayError:** Used to replace existing process delegate specific for this instance

> **onSubProcessStarted:** Used to replace existing process delegate specific for this instance

> **onSubProcessCompleted:** Used to replace existing process delegate specific for this instance

> **onSubProcessError:** Used to replace existing process delegate specific for this instance

> **onStateChange:** Used to replace existing process delegate specific for this instance

> **onElementAborted:** Used to replace existing process delegate specific for this instance

> **isEventStartValid:** Used to replace existing process delegate specific for this instance

> **isProcessStartValid:** Used to replace existing process delegate specific for this instance

> **isFlowValid:** Used to replace existing process delegate specific for this instance

> **processBusinessRuleTask:** Used to replace existing process delegate specific for this instance

> **beginManualTask:** Used to replace existing process delegate specific for this instance

> **processRecieveTask:** Used to replace existing process delegate specific for this instance

> **processScriptTask:** Used to replace existing process delegate specific for this instance

> **processSendTask:** Used to replace existing process delegate specific for this instance

> **processServiceTask:** Used to replace existing process delegate specific for this instance

> **processTask:** Used to replace existing process delegate specific for this instance

> **beginUserTask:** Used to replace existing process delegate specific for this instance

> #####Return value
> an instance of IProcessInstance if successful or null it failed

####Diagram(Org.Reddragonit.BpmEngine.ImageOuputTypes)
Called to render a PNG image of the process
> #####Parameters
> **outputVariables:** Set true to include outputting variables into the image

> #####Return value
> A Bitmap containing a rendered image of the process

####BeginProcess(System.Collections.Generic.Dictionary{System.String,System.Object},Org.Reddragonit.BpmEngine.LogLine,Org.Reddragonit.BpmEngine.LogException,Org.Reddragonit.BpmEngine.OnElementEvent,Org.Reddragonit.BpmEngine.OnElementEvent,Org.Reddragonit.BpmEngine.OnElementEvent,Org.Reddragonit.BpmEngine.OnElementEvent,Org.Reddragonit.BpmEngine.OnElementEvent,Org.Reddragonit.BpmEngine.OnElementEvent,Org.Reddragonit.BpmEngine.OnProcessEvent,Org.Reddragonit.BpmEngine.OnProcessEvent,Org.Reddragonit.BpmEngine.OnProcessErrorEvent,Org.Reddragonit.BpmEngine.OnFlowComplete,Org.Reddragonit.BpmEngine.OnFlowComplete,Org.Reddragonit.BpmEngine.OnElementEvent,Org.Reddragonit.BpmEngine.OnElementEvent,Org.Reddragonit.BpmEngine.OnElementEvent,Org.Reddragonit.BpmEngine.OnElementEvent,Org.Reddragonit.BpmEngine.OnElementEvent,Org.Reddragonit.BpmEngine.OnElementEvent,Org.Reddragonit.BpmEngine.OnStateChange,Org.Reddragonit.BpmEngine.OnElementAborted,Org.Reddragonit.BpmEngine.IsEventStartValid,Org.Reddragonit.BpmEngine.IsProcessStartValid,Org.Reddragonit.BpmEngine.IsFlowValid,Org.Reddragonit.BpmEngine.ProcessTask,Org.Reddragonit.BpmEngine.StartManualTask,Org.Reddragonit.BpmEngine.ProcessTask,Org.Reddragonit.BpmEngine.ProcessTask,Org.Reddragonit.BpmEngine.ProcessTask,Org.Reddragonit.BpmEngine.ProcessTask,Org.Reddragonit.BpmEngine.ProcessTask,Org.Reddragonit.BpmEngine.StartUserTask,Org.Reddragonit.BpmEngine.LogLevels)
Called to start and instance of the defined BusinessProcess
> #####Parameters
> **pars:** The variables to start the process with

> **logLine:** Used to replace existing process delegate specific for this instance

> **logException:** Used to replace existing process delegate specific for this instance

> **onEventStarted:** Used to replace existing process delegate specific for this instance

> **onEventCompleted:** Used to replace existing process delegate specific for this instance

> **onEventError:** Used to replace existing process delegate specific for this instance

> **onTaskStarted:** Used to replace existing process delegate specific for this instance

> **onTaskCompleted:** Used to replace existing process delegate specific for this instance

> **onTaskError:** Used to replace existing process delegate specific for this instance

> **onProcessStarted:** Used to replace existing process delegate specific for this instance

> **onProcessCompleted:** Used to replace existing process delegate specific for this instance

> **onProcessError:** Used to replace existing process delegate specific for this instance

> **onSequenceFlowCompleted:** Used to replace existing process delegate specific for this instance

> **onMessageFlowCompleted:** Used to replace existing process delegate specific for this instance

> **onGatewayStarted:** Used to replace existing process delegate specific for this instance

> **onGatewayCompleted:** Used to replace existing process delegate specific for this instance

> **onGatewayError:** Used to replace existing process delegate specific for this instance

> **onSubProcessStarted:** Used to replace existing process delegate specific for this instance

> **onSubProcessCompleted:** Used to replace existing process delegate specific for this instance

> **onSubProcessError:** Used to replace existing process delegate specific for this instance

> **onStateChange:** Used to replace existing process delegate specific for this instance

> **onElementAborted:** Used to replace existing process delegate specific for this instance

> **isEventStartValid:** Used to replace existing process delegate specific for this instance

> **isProcessStartValid:** Used to replace existing process delegate specific for this instance

> **isFlowValid:** Used to replace existing process delegate specific for this instance

> **processBusinessRuleTask:** Used to replace existing process delegate specific for this instance

> **beginManualTask:** Used to replace existing process delegate specific for this instance

> **processRecieveTask:** Used to replace existing process delegate specific for this instance

> **processScriptTask:** Used to replace existing process delegate specific for this instance

> **processSendTask:** Used to replace existing process delegate specific for this instance

> **processServiceTask:** Used to replace existing process delegate specific for this instance

> **processTask:** Used to replace existing process delegate specific for this instance

> **beginUserTask:** Used to replace existing process delegate specific for this instance

> #####Return value
> a process instance if the process was successfully started

####Dispose
Called to Dispose of the given process instance.

####Equals(System.Object)
Compares a given process instance to this instance to see if they are the same.
> #####Parameters
> **obj:** The Business Process instance to compare this one to.

> #####Return value
> true if they are the same, false if they are not.

####GetHashCode
Returns the HashCode of the Business Process instance.
> #####Return value
> 

##Reddragonit.BpmEngine.OnElementEvent
            
This delegate is implemented to get triggered when a process element has been started, completed or errored.
            
As it is an event driven delegate, the process will continue on without waiting for the delegate to finish.
            
> **element:** The process element that is starting, has completed or has errored.

            
> **variables:** The process variables being provided to the event when it started,completed or errored.

            
                public void _OnElementStarted(IStepElement element,IReadonlyVariables variables){
                    Console.WriteLine("Element {0} inside process {1} has been started with the following variables:",element.id,element.Process.id);
                    foreach (string key in variables.FullKeys){
                        Console.WriteLine("\t{0}:{1}",key,variables[key]);
                    }
                }
            
        

##Reddragonit.BpmEngine.OnElementAborted
            
This delegate is implemented to get triggered when a process element has been aborted.
            
As it is an event driven delegate, the process will continue on without waiting for the delegate to finish.
            
> **element:** The process element that is being aborted.

            
> **source:** The process element that is causing the abort.

            
> **variables:** The process variables being provided to the event it is being aborted.

            
                public void _OnElementAborted(IElement element,IElement source,IReadonlyVariables variables){
                    Console.WriteLine("Element {0} inside process {1} has been aborted by {2} with the following variables:",element.id,element.Process.id,source.id);
                    foreach (string key in variables.FullKeys){
                        Console.WriteLine("\t{0}:{1}",key,variables[key]);
                    }
                }
            
        

##Reddragonit.BpmEngine.OnProcessEvent
            
This delegate is implemented to get triggered when a Process has been started or completed.
            
As it is an event driven delegate, the process will continue on without waiting for the delegate to finish.
            
> **process:** The Process being started or completed

            
> **variables:** The process variables at the the time of the Process Start or Completion

            
                public void _ProcessStarted(IElement process,IReadonlyVariables variables){
                    Console.WriteLine("Process {0} has been started with the following variables:",process.id);
                    foreach (string key in variables.FullKeys){
                        Console.WriteLine("\t{0}:{1}",key,variables[key]);
                    }
                }
            
        

##Reddragonit.BpmEngine.OnFlowComplete
            
This delegate is implemented to get triggered when a process flow has been completed.
            
As it is an event driven delegate, the process will continue on without waiting for the delegate to finish.
            
> **element:** The process flow that has been completed.

            
> **variables:** The process variables being provided to the event when it completed.

            
                public void _OnFlowCompleted(IElement element,IReadonlyVariables variables){
                    Console.WriteLine("Flow {0} inside process {1} has been started with the following variables:",element.id,element.Process.id);
                    foreach (string key in variables.FullKeys){
                        Console.WriteLine("\t{0}:{1}",key,variables[key]);
                    }
                }
            
        

##Reddragonit.BpmEngine.OnProcessErrorEvent
            
This delegate is implemented to get triggered when a Process has an Error
            
As it is an event driven delegate, the process will continue on without waiting for the delegate to finish. As well as the variables container will have Error set to the Exception that occured.
            
> **process:** The process that the error is contained in

            
> **sourceElement:** The Process Element that is the source of the error

            
> **variables:** The process variables at the time of the Error

            
                public void _ProcessError(IElement process,IElement sourceElement, IReadonlyVariables variables){
                    Console.WriteLine("Element {0} inside process {1} had the error {2} occur with the following variables:",new object[]{sourceElement.id,process.id,variables.Error.Message});
                    foreach (string key in variables.FullKeys){
                        Console.WriteLine("\t{0}:{1}",key,variables[key]);
                    }
                }
            
        

##Reddragonit.BpmEngine.OnStateChange
            
This delegate is implemented to get triggered when the Process State changes. The state may not be usable externally without understanding its structure, however, capturing these events allows for the storage of a process state externally to be brought back in on a process restart.
            
> **stateDocument:** The XML Document containing the Process State

            
                public void _StateChange(XmlDocument stateDocument){
                    Console.WriteLine("Current Process State: \n{0}",stateDocument.OuterXML);
                }
            
        

##Reddragonit.BpmEngine.IsEventStartValid
            
This delegate is implemented to get triggered when determining if an Event Start is valid (i.e. can this event start)
            
This delegate is useful when adding additional elements through the extension element that are custom to your code. It will be called with the given starting element that can be checked against additional components to decide if the start event is valid for a process. If valid, return true to initiate the containing process.
            
> **Event:** The Start Event that is being checked

            
> **variables:** The process variables at the time of the check

            
> 
            
            
            XML:
            <bpmn:startEvent id="StartEvent_0ikjhwl">
             <bpmn:extensionElements>
               <DateRange start="2020-01-01 00:00:00" end="2020-12-31 11:59:59"/>
             </bpmn:extensionElements>
             <bpmn:outgoing>SequenceFlow_1kh3jxa</bpmn:outgoing>
            </bpmn:startEvent>
            
            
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
            
            
        

##Reddragonit.BpmEngine.IsProcessStartValid
            
This delegate is implemented to get triggered when determining if a Process is valid to Start
            
This delegate is useful when adding additional elements through the extension element that are custom to your code.It will be called with the given process element that can be checked against additional components to decide if the start is valid for a process. If valid, return true to allow the system to continue to locate a valid start event within that process.
            
> **process:** The Process that is being checked

            
> **variables:** The process variables at the time of the check

            
> 
            
            
            XML:
            <bpmn:process id="Process_1" isExecutable="false">
             ...
             <bpmn:extensionElements>
               <DateRange start="2020-01-01 00:00:00" end="2020-12-31 11:59:59"/>
             </bpmn:extensionElements>
            </bpmn:process>
            
            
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
            
            
        

##Reddragonit.BpmEngine.IsFlowValid
            
This delegate is implemented to get triggered when determining if a Flow is a valid path
            
This delegate is useful when adding additional elements through the extension element that are custom to your code.It will be called with the given flow element that can be checked against additional components to decide if the flow is a valid next step in the process. If valid, return true to allow the system to continue along the supplied flow.
            
> **flow:** The process Flow that is being checked

            
> **variables:** The process variables at the time of the check

            
> 
            
            
            XML:
            <bpmn:outgoing>SequenceFlow_1jma3bu
             <bpmn:extensionElements>
               <DateRange start="2020-01-01 00:00:00" end="2020-12-31 11:59:59"/>
             </bpmn:extensionElements>
            </bpmn:outgoing>
            
            
            public bool _FlowValid(IElement flow, IVariables variables){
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
            
            
        

##Reddragonit.BpmEngine.ProcessTask
            
This delegate is implemented to process a Process Task (This can be a Business Rule, Script, Send, Service and Task)
            
Use of the bpmn:extension element to add additional components to the Task is recommended in order to implement your own piece of functionality used in handling of a Task.
            
> **task:** The Task being processed

            
            
            XML:
            <bpmn:businessRuleTask id="BusinessRule_0ikjhwl">
             <bpmn:extensionElements>
               <Analysis outputVariable="averageCost" inputs="Cost" formula="Average"/>
               <Analysis outputVariable="totalQuantity" inputs="Quantity" formula="Sum"/>
             </bpmn:extensionElements>
             <bpmn:outgoing>SequenceFlow_1kh3jxa</bpmn:outgoing>
            </bpmn:startEvent>
            
            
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
            
            
        

##Reddragonit.BpmEngine.StartManualTask
            
This delegate is implemented to start a Manual Task
            
Use of the bpmn:extension element to add additional components to the Task is recommended in order to implement your own piece of functionality used in handling of a Task.
            
> **task:** The Task being started

            
            
            XML:
            <bpmn:manualTask id="ManualTask_0ikjhwl">
             <bpmn:extensionElements>
               <Question prompt="What is the answer to the life, universe and everything" answer_property="answer"/>
             </bpmn:extensionElements>
             <bpmn:outgoing>SequenceFlow_1kh3jxa</bpmn:outgoing>
            </bpmn:startEvent>
            
            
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
            
            
        

##Reddragonit.BpmEngine.StartUserTask
            
This delegate is implemented to start a User Task
            
Use of the bpmn:extension element to add additional components to the Task is recommended in order to implement your own piece of functionality used in handling of a Task.
            
> **task:** The Task being started

            
            
            XML:
            <bpmn:userTask id="UserTask_0ikjhwl">
             <bpmn:extensionElements>
               <Question prompt="What is the answer to the life, universe and everything" answer_property="answer"/>
             </bpmn:extensionElements>
             <bpmn:outgoing>SequenceFlow_1kh3jxa</bpmn:outgoing>
            </bpmn:startEvent>
            
            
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
            
            
        

##Reddragonit.BpmEngine.LogLine
            
This delegate is implemented to be called when a Log Line Entry is made by a process. This can be used to log items externally, to a file, database, or logging engine implemented outside of the library.
            
> **callingElement:** The Process Element Calling the Log Line (may be null)

            
> **assembly:** The AssemblyName for the source of the line

            
> **fileName:** The source file name for the log entry

            
> **lineNumber:** The source line number for the log entry

            
> **level:** The log level for the entry

            
> **timestamp:** The timestamp of when the log entry occured

            
> **message:** The log entry

        

##Reddragonit.BpmEngine.LogException
            
This delegate is implemented to be called when a Log Exception is made by a process. This can be used to log exceptions externally, to a file, database, or logging engine implemented outside of the library.
            
> **callingElement:** The Process Element Calling the Log Exception (may be null)

            
> **assembly:** The AssemblyName for the source of the exception

            
> **fileName:** The source file name for the exception

            
> **lineNumber:** The source line number for the exception

            
> **timestamp:** The timestamp of when the exception occured

            
> **exception:** The exception that occured

        

##Reddragonit.BpmEngine.Drawing.GifEncoder
            
Cloned from https://raw.githubusercontent.com/DataDink/Bumpkit/master/BumpKit/BumpKit/GifEncoder.cs Encodes multiple images as an animated gif to a stream. ALWAYS ALWAYS ALWAYS wire this up in a using block Disposing the encoder will complete the file. Uses default .net GIF encoding and adds animation headers.
        
###Methods


####Constructor
Encodes multiple images as an animated gif to a stream. ALWAYS ALWAYS ALWAYS wire this in a using block Disposing the encoder will complete the file. Uses default .net GIF encoding and adds animation headers.
> #####Parameters
> **stream:** The stream that will be written to.


####AddFrame(Org.Reddragonit.BpmEngine.Drawing.GifEncoder.sFramePart[])
Adds a frame to this animation.
> #####Parameters
> **img:** The image to add


##Reddragonit.BpmEngine.LogLevels
            
This enumartor is used to specify the level of logging a process will log within its state. It is also used to specify the log level messages recieved through the log line delegate are applied to.
        
###Fields

####None
No Logging
####Fatal
Fatal messages only
####Error
Error and Fatal messages only
####Info
Informational, Error and Fatal messages
####Debug
Debug messages, this will log the most information and will log all other levels.

##Reddragonit.BpmEngine.ImageOuputTypes
            
This enumartor is used to specify the format of the diagram image to output
        
###Fields

####Jpeg
JPEG
####Png
PNG
####Bmp
Bitmap

##Reddragonit.BpmEngine.InvalidProcessDefinitionException
            
This Exception gets thrown on the loading of a Process Definition inside a BusinessProcess class when the definition is found to be invalid.
        
###Properties

####ProcessExceptions
The Exception(s) thrown during the validation process.

##Reddragonit.BpmEngine.MissingAttributeException
            
This Exception is thrown when a required attribute is missing from an Element found within the definition
        

##Reddragonit.BpmEngine.InvalidAttributeValueException
            
This Exception is thrown when an attribute value is not valid on an Element found within the definition
        

##Reddragonit.BpmEngine.InvalidElementException
            
This Exception is thrown when an Element found within the definition is not valid
        

##Reddragonit.BpmEngine.NotSuspendedException
            
This Exception is thrown when a Business Process is told to Resume but is not Suspended
        

##Reddragonit.BpmEngine.Interfaces.IElement
            
This interface is the parent interface for ALL process elements (which are XML nodes)
        
###Properties

####id
The unique ID of the element from the process
####SubNodes
The child XMLNodes from the process element
####Item(System.String)
This is called to get an attribute value from the process element The name of the attribute
####ExtensionElement
The extensions element if it exists. This element is what is used in BPMN 2.0 to house additional components outside of the definition that woudl allow you to extend the definition beyond the business process diagraming and into more of a realm for building it. Such as Script and Condition elements that this library implements.
###Methods


####Debug(System.String)
Called to log a debug level message
> #####Parameters
> **message:** The string message


####Debug(System.String,System.Object[])
Called to log a debug level message
> #####Parameters
> **message:** The string formatted message

> **args:** The arguments to be fed into a string format call agains the message


####Info(System.String)
Called to log an info level message
> #####Parameters
> **message:** The string message


####Info(System.String,System.Object[])
Called to log an info level message
> #####Parameters
> **message:** The string formatted message

> **args:** The arguments to be fed into a string format call agains the message


####Error(System.String)
Called to log an error level message
> #####Parameters
> **message:** The string message


####Error(System.String,System.Object[])
Called to log an error level message
> #####Parameters
> **message:** The string formatted message

> **args:** The arguments to be fed into a string format call agains the message


####Fatal(System.String)
Called to log a fatal level message
> #####Parameters
> **message:** The string message


####Fatal(System.String,System.Object[])
Called to log a fatal level message
> #####Parameters
> **message:** The string formatted message

> **args:** The arguments to be fed into a string format call agains the message


####Exception(System.Exception)
Called to log an exception
> #####Parameters
> **exception:** The Exception that occured

> #####Return value
> The exception that was passed as an arguement to allow for throwing

##Reddragonit.BpmEngine.Interfaces.IProcessInstance
            
This interface defines a running instance of a Business Process and will have its own Unique ID. It contains its own state defining the state of this instance.
        
###Properties

####Document
The XML Document that was supplied to the constructor containing the BPMN 2.0 definition
####CurrentState
The Process State of this instance
####StateLogLevel
The log level to use inside the state document for logging
####Item(System.String)
This is used to access the values of the process runtime and definition constants The name of the variable The value of the variable
####Keys
Called to obtain the names of all process runtime and definition constants
###Methods


####Resume
Called to Resume a suspended process. Will fail if the process is not currently suspended.

####Diagram(System.Boolean,Org.Reddragonit.BpmEngine.ImageOuputTypes)
Called to render a PNG image of the process at its current state
> #####Parameters
> **outputVariables:** Set true to include outputting variables into the image

> **type:** The image format to encode the diagram in

> #####Return value
> A Bitmap containing a rendered image of the process at its current state

####Animate(System.Boolean)
Called to render an animated version of the process (output in GIF format). This will animate each step of the process using the current state.
> #####Parameters
> **outputVariables:** Set true to output the variables into the diagram

> #####Return value
> a binary array of data containing the animated GIF

####Suspend
Called to suspend this instance

####WaitForCompletion
Used to lock a Thread into waiting for the process to complete
> #####Return value
> the result of calling WaitOne on the Process Complete manual reset event

####WaitForCompletion(System.Int32)
Used to lock a Thread into waiting for the process to complete including a timeout
> #####Parameters
> **millisecondsTimeout:** The timeout for the process to complete

> #####Return value
> the result of calling WaitOne(millisecondsTimeout) on the Process Complete manual reset event

####WaitForCompletion(System.TimeSpan)
Used to lock a Thread into waiting for the process to complete including a timeout
> #####Parameters
> **timeout:** The timeout for the process to complete

> #####Return value
> the result of calling WaitOne(timeout) on the Process Complete manual reset event

####WaitForCompletion(System.Int32,System.Boolean)
Used to lock a Thread into waiting for the process to complete including a timeout and exit context
> #####Parameters
> **millisecondsTimeout:** The timeout for the process to complete

> **exitContext:** The exitContext variable

> #####Return value
> the result of calling WaitOne(millisecondsTimeout,exitContext) on the Process Complete manual reset event

####WaitForCompletion(System.TimeSpan,System.Boolean)
Used to lock a Thread into waiting for the process to complete including a timeout and exit context
> #####Parameters
> **timeout:** The timeout for the process to complete

> **exitContext:** The exitContext variable

> #####Return value
> the result of calling WaitOne(timeout,exitContext) on the Process Complete manual reset event

####GetUserTask(System.String)
Used to get an Active User Task by supplying the task ID
> #####Parameters
> **taskID:** The id of the task to load

> #####Return value
> The User task specified from the business process. If it cannot be found or the Task is not waiting it will return null.

####GetManualTask(System.String)
Used to get an Active Manual Task by supplying the task ID
> #####Parameters
> **taskID:** The id of the task to load

> #####Return value
> The User task specified from the business process. If it cannot be found or the Task is not waiting it will return null.

##Reddragonit.BpmEngine.Interfaces.IReadonlyVariables
            
This interface defines a Read Only version of the process variables container. These are using in event delegates as the process variables cannot be changed by events.
        
###Properties

####Item(System.String)
Called to get the value of a process variable The name of the process variable The value of the variable or null if not found
####Keys
Called to get a list of all process variable names available
####Error
The error that occured, assuming this was passed to an error event delgate this will have a value

##Reddragonit.BpmEngine.Interfaces.IStepElement
            
This interface implements Step Elements in a process. These are elements that are containg both within a Process and a Lane and have properties to access those objects.
        
###Properties

####Process
The process containing this element
####SubProcess
The SubProcess containing this element, if the element is within a subprocess
####Lane
The Lane within the process containing this element

##Reddragonit.BpmEngine.Interfaces.IVariables
            
This interface defines a container to house the process variables and allows for editing of those variables.
        
###Properties

####Item(System.String)
Called to get or set the value of a process variable The name of the process variable The value of the process variable or null if not found
####Keys
Called to get a list of all process variable names available
####FullKeys
Called to get a list of all process variable names available, including process definition constants and runtime constants

##Reddragonit.BpmEngine.MT19937
            
Generates pseudo-random numbers using the Mersenne Twister algorithm.
            
See http://www.math.sci.hiroshima-u.ac.jp/~m-mat/MT/emt.html for details on the algorithm.
        
###Methods


####Constructor
Creates a new pseudo-random number generator with a given seed.
> #####Parameters
> **seed:** A value to use as a seed.


####Constructor
new (). is used for the seed.
Creates a new pseudo-random number generator with a default seed.

####Constructor
Creates a pseudo-random number generator initialized with the given array.
> #####Parameters
> **initKey:** The array for initializing keys.


####NextUInt32
Returns the next pseudo-random .
> #####Return value
> A pseudo-random value.

####NextUInt32(System.UInt32)
Returns the next pseudo-random up to .
> #####Parameters
> **maxValue:** The maximum value of the pseudo-random number to create.

> #####Return value
> A pseudo-random value which is at most .

####NextUInt32(System.UInt32,System.UInt32)
Returns the next pseudo-random at least and up to .
> #####Parameters
> **minValue:** The minimum value of the pseudo-random number to create.

> **maxValue:** The maximum value of the pseudo-random number to create.

> #####Return value
> A pseudo-random value which is at least and at most .
> #####Exceptions
> **System.ArgumentOutOfRangeException:** If >= .


####Next
Returns the next pseudo-random .
> #####Return value
> A pseudo-random value.

####Next(System.Int32)
Returns the next pseudo-random up to .
> #####Parameters
> **maxValue:** The maximum value of the pseudo-random number to create.

> #####Return value
> A pseudo-random value which is at most .
> #####Exceptions
> **System.ArgumentOutOfRangeException:** When < 0.


####Next(System.Int32,System.Int32)
Returns the next pseudo-random at least and up to .
> #####Parameters
> **minValue:** The minimum value of the pseudo-random number to create.

> **maxValue:** The maximum value of the pseudo-random number to create.

> #####Return value
> A pseudo-random Int32 value which is at least and at most .
> #####Exceptions
> **System.ArgumentOutOfRangeException:** If >= .


####NextBytes(System.Byte[])
Fills a buffer with pseudo-random bytes.
> #####Parameters
> **buffer:** The buffer to fill.

> #####Exceptions
> **System.ArgumentNullException:** If == .


####NextDouble
There are two common ways to create a double floating point using MT19937: using and dividing by 0xFFFFFFFF + 1, or else generating two double words and shifting the first by 26 bits and adding the second. In a newer measurement of the randomness of MT19937 published in the journal "Monte Carlo Methods and Applications, Vol. 12, No. 5-6, pp. 385 – 393 (2006)" entitled "A Repetition Test for Pseudo-Random Number Generators", it was found that the 32-bit version of generating a double fails at the 95% confidence level when measuring for expected repetitions of a particular number in a sequence of numbers generated by the algorithm. Due to this, the 53-bit method is implemented here and the 32-bit method of generating a double is not. If, for some reason, the 32-bit method is needed, it can be generated by the following: (Double)NextUInt32() / ((UInt64)UInt32.MaxValue + 1);
Returns the next pseudo-random value.
> #####Return value
> A pseudo-random double floating point value.

####NextDouble(System.Boolean)
Returns a pseudo-random number greater than or equal to zero, and either strictly less than one, or less than or equal to one, depending on the value of the given parameter.
> #####Parameters
> **includeOne:** If , the pseudo-random number returned will be less than or equal to one; otherwise, the pseudo-random number returned will be strictly less than one.

> #####Return value
> If is , this method returns a double-precision pseudo-random number greater than or equal to zero, and less than or equal to one. If is , this method returns a double-precision pseudo-random number greater than or equal to zero and strictly less than one.

####NextDoublePositive
Returns a pseudo-random number greater than 0.0 and less than 1.0.
> #####Return value
> A pseudo-random number greater than 0.0 and less than 1.0.

####NextSingle
Returns a pseudo-random number between 0.0 and 1.0.
> #####Return value
> A single-precision floating point number greater than or equal to 0.0, and less than 1.0.

####NextSingle(System.Boolean)
Returns a pseudo-random number greater than or equal to zero, and either strictly less than one, or less than or equal to one, depending on the value of the given boolean parameter.
> #####Parameters
> **includeOne:** If , the pseudo-random number returned will be less than or equal to one; otherwise, the pseudo-random number returned will be strictly less than one.

> #####Return value
> If is , this method returns a single-precision pseudo-random number greater than or equal to zero, and less than or equal to one. If is , this method returns a single-precision pseudo-random number greater than or equal to zero and strictly less than one.

####NextSinglePositive
Returns a pseudo-random number greater than 0.0 and less than 1.0.
> #####Return value
> A pseudo-random number greater than 0.0 and less than 1.0.

####GenerateUInt32
Generates a new pseudo-random .
> #####Return value
> A pseudo-random .

##Reddragonit.BpmEngine.sFile
            
This structure is used to house a File associated within a process instance. It is used to both store, encode, decode and retreive File variables inside the process state.
        
###Properties

####Name
The name of the File.
####Extension
The extension of the File.
####ContentType
The content type tag for the File. e.g. text/html
####Content
The binary content of the File.
###Methods


####Constructor
Create a new Empty File, only specifying the name and extension.
> #####Parameters
> **name:** Becomes the Name property of the File.

> **extension:** Becomes the Extension property of the File.


####Constructor
Create with new File with a given content.
> #####Parameters
> **name:** Becomes the Name property of the File.

> **extension:** Becomes the Extension property of the File.

> **content:** Becomes the Content property of the File.


####Constructor
Create with new File with a given content and Content Type.
> #####Parameters
> **name:** Becomes the Name property of the File.

> **extension:** Becomes the Extension property of the File.

> **contentType:** Becomes the ContentType property of the File.

> **content:** Becomes the Content property of the File.


##Reddragonit.BpmEngine.sProcessRuntimeConstant
            
This structure is used to specify a Process Runtime Constant. These Constants are used as a Dynamic Constant, so a read only variable within the process that can be unique to the instance running, only a constant to that specific process instance.
        
###Properties

####Name
The Name of the variable.
####Value
The Value of the variable.
###Methods


####Constructor
Create a new Process Runtime Constant with the given name and value.
> #####Parameters
> **name:** Becomes the Name property of the variable.

> **value:** Becomes the Value property of the variable.
