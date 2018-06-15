<a name='contents'></a>
##### Namespace

Org.Reddragonit.BpmEngine.Interfaces

##### Summary

This interface is the parent interface for ALL process elements (which are XML nodes)

  - [ExtensionElement](#P-Org-Reddragonit-BpmEngine-Interfaces-IElement-ExtensionElement 'Org.Reddragonit.BpmEngine.Interfaces.IElement.ExtensionElement')
  - [id](#P-Org-Reddragonit-BpmEngine-Interfaces-IElement-id 'Org.Reddragonit.BpmEngine.Interfaces.IElement.id')
  - [Item](#P-Org-Reddragonit-BpmEngine-Interfaces-IElement-Item-System-String- 'Org.Reddragonit.BpmEngine.Interfaces.IElement.Item(System.String)')
  - [SubNodes](#P-Org-Reddragonit-BpmEngine-Interfaces-IElement-SubNodes 'Org.Reddragonit.BpmEngine.Interfaces.IElement.SubNodes')

<a name='P-Org-Reddragonit-BpmEngine-Interfaces-IElement-ExtensionElement'></a>
### ExtensionElement `property` [#](#P-Org-Reddragonit-BpmEngine-Interfaces-IElement-ExtensionElement 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The extensions element if it exists. This element is what is used in BPMN 2.0 to house additional components outside of the definition that woudl allow you to extend the definition beyond the business process diagraming and into more of a realm for building it. Such as Script and Condition elements that this library implements.

<a name='P-Org-Reddragonit-BpmEngine-Interfaces-IElement-id'></a>
### id `property` [#](#P-Org-Reddragonit-BpmEngine-Interfaces-IElement-id 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The unique ID of the element from the process

<a name='P-Org-Reddragonit-BpmEngine-Interfaces-IElement-Item-System-String-'></a>
### Item `property` [#](#P-Org-Reddragonit-BpmEngine-Interfaces-IElement-Item-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

This is called to get an attribute value from the process element

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| attributeName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the attribute |

<a name='P-Org-Reddragonit-BpmEngine-Interfaces-IElement-SubNodes'></a>
### SubNodes `property` [#](#P-Org-Reddragonit-BpmEngine-Interfaces-IElement-SubNodes 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The child XMLNodes from the process element
