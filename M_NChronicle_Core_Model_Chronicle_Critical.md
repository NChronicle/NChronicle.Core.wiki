# Chronicle.Critical Method (Exception, String[])
 

Record a [Critical](T_NChronicle_Core_Model_ChronicleLevel) level <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> with the specified *tags*.

**Namespace:**&nbsp;[NChronicle.Core.Model](N_NChronicle_Core_Model)<br />**Assembly:**&nbsp;NChronicle.Core (in NChronicle.Core.dll) Version: 1.0.3.0 (1.0.3.0)

## Syntax

**C#**<br />
``` C#
public void Critical(
	Exception exception,
	params string[] tags
)
```

**VB**<br />
``` VB
Public Sub Critical ( 
	exception As Exception,
	ParamArray tags As String()
)
```

**F#**<br />
``` F#
abstract Critical : 
        exception : Exception * 
        tags : string[] -> unit 
override Critical : 
        exception : Exception * 
        tags : string[] -> unit 
```


#### Parameters
&nbsp;<dl><dt>exception</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br /><a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> to be recorded.</dd><dt>tags</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />Tags to be appended to this record.</dd></dl>

#### Implements
[IChronicle.Critical(Exception, String[])](M_NChronicle_Core_Interfaces_IChronicle_Critical)<br />

## See Also


#### Reference
[Chronicle Class](T_NChronicle_Core_Model_Chronicle)<br />[Critical Overload](Overload_NChronicle_Core_Model_Chronicle_Critical)<br />[NChronicle.Core.Model Namespace](N_NChronicle_Core_Model)<br />
