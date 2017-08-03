# Chronicle.Critical Method (String, Exception, String[])
 

Record a [Critical](T_NChronicle_Core_Model_ChronicleLevel) level message and <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> with the specified *tags*.

**Namespace:**&nbsp;[NChronicle.Core.Model](N_NChronicle_Core_Model)<br />**Assembly:**&nbsp;NChronicle.Core (in NChronicle.Core.dll) Version: 1.0.3.0 (1.0.3.0)

## Syntax

**C#**<br />
``` C#
public void Critical(
	string message,
	Exception exception,
	params string[] tags
)
```

**VB**<br />
``` VB
Public Sub Critical ( 
	message As String,
	exception As Exception,
	ParamArray tags As String()
)
```

**F#**<br />
``` F#
abstract Critical : 
        message : string * 
        exception : Exception * 
        tags : string[] -> unit 
override Critical : 
        message : string * 
        exception : Exception * 
        tags : string[] -> unit 
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Message to be recorded.</dd><dt>exception</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br /><a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> to be recorded.</dd><dt>tags</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />Tags to be appended to this record.</dd></dl>

#### Implements
[IChronicle.Critical(String, Exception, String[])](M_NChronicle_Core_Interfaces_IChronicle_Critical_1)<br />

## See Also


#### Reference
[Chronicle Class](T_NChronicle_Core_Model_Chronicle)<br />[Critical Overload](Overload_NChronicle_Core_Model_Chronicle_Critical)<br />[NChronicle.Core.Model Namespace](N_NChronicle_Core_Model)<br />
