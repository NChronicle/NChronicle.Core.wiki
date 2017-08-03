# Chronicle.Info Method (Exception, String[])
 

Record a [Info](T_NChronicle_Core_Model_ChronicleLevel) level <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> with the specified *tags*.

**Namespace:**&nbsp;[NChronicle.Core.Model](N_NChronicle_Core_Model)<br />**Assembly:**&nbsp;NChronicle.Core (in NChronicle.Core.dll) Version: 1.0.3.0 (1.0.3.0)

## Syntax

**C#**<br />
``` C#
public void Info(
	Exception exception,
	params string[] tags
)
```

**VB**<br />
``` VB
Public Sub Info ( 
	exception As Exception,
	ParamArray tags As String()
)
```

**F#**<br />
``` F#
abstract Info : 
        exception : Exception * 
        tags : string[] -> unit 
override Info : 
        exception : Exception * 
        tags : string[] -> unit 
```


#### Parameters
&nbsp;<dl><dt>exception</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br /><a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> to be recorded.</dd><dt>tags</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />Tags to be appended to this record.</dd></dl>

#### Implements
[IChronicle.Info(Exception, String[])](M_NChronicle_Core_Interfaces_IChronicle_Info)<br />

## See Also


#### Reference
[Chronicle Class](T_NChronicle_Core_Model_Chronicle)<br />[Info Overload](Overload_NChronicle_Core_Model_Chronicle_Info)<br />[NChronicle.Core.Model Namespace](N_NChronicle_Core_Model)<br />
