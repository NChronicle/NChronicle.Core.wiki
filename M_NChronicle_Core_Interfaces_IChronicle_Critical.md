# IChronicle.Critical Method (Exception, String[])
 

Record a [Critical](T_NChronicle_Core_Model_ChronicleLevel) level <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> with the specified *tags*.

**Namespace:**&nbsp;[NChronicle.Core.Interfaces](N_NChronicle_Core_Interfaces)<br />**Assembly:**&nbsp;NChronicle.Core (in NChronicle.Core.dll) Version: 1.0.3.0 (1.0.3.0)

## Syntax

**C#**<br />
``` C#
void Critical(
	Exception exception,
	params string[] tags
)
```

**VB**<br />
``` VB
Sub Critical ( 
	exception As Exception,
	ParamArray tags As String()
)
```

**F#**<br />
``` F#
abstract Critical : 
        exception : Exception * 
        tags : string[] -> unit 

```


#### Parameters
&nbsp;<dl><dt>exception</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br /><a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> to be recorded.</dd><dt>tags</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />Tags to be appended to this record.</dd></dl>

## See Also


#### Reference
[IChronicle Interface](T_NChronicle_Core_Interfaces_IChronicle)<br />[Critical Overload](Overload_NChronicle_Core_Interfaces_IChronicle_Critical)<br />[NChronicle.Core.Interfaces Namespace](N_NChronicle_Core_Interfaces)<br />
