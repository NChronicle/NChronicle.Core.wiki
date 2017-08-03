# IChronicle.Critical Method (String, String[])
 

Record a [Critical](T_NChronicle_Core_Model_ChronicleLevel) level message with the specified *tags*.

**Namespace:**&nbsp;[NChronicle.Core.Interfaces](N_NChronicle_Core_Interfaces)<br />**Assembly:**&nbsp;NChronicle.Core (in NChronicle.Core.dll) Version: 1.0.3.0 (1.0.3.0)

## Syntax

**C#**<br />
``` C#
void Critical(
	string message,
	params string[] tags
)
```

**VB**<br />
``` VB
Sub Critical ( 
	message As String,
	ParamArray tags As String()
)
```

**F#**<br />
``` F#
abstract Critical : 
        message : string * 
        tags : string[] -> unit 

```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Message to be recorded.</dd><dt>tags</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />Tags to be appended to this record.</dd></dl>

## See Also


#### Reference
[IChronicle Interface](T_NChronicle_Core_Interfaces_IChronicle)<br />[Critical Overload](Overload_NChronicle_Core_Interfaces_IChronicle_Critical)<br />[NChronicle.Core.Interfaces Namespace](N_NChronicle_Core_Interfaces)<br />
