# IChronicle.Warning Method (String, String[])
 

Record a [Warning](T_NChronicle_Core_Model_ChronicleLevel) level message with the specified *tags*.

**Namespace:**&nbsp;[NChronicle.Core.Interfaces](N_NChronicle_Core_Interfaces)<br />**Assembly:**&nbsp;NChronicle.Core (in NChronicle.Core.dll) Version: 1.0.3.0 (1.0.3.0)

## Syntax

**C#**<br />
``` C#
void Warning(
	string message,
	params string[] tags
)
```

**VB**<br />
``` VB
Sub Warning ( 
	message As String,
	ParamArray tags As String()
)
```

**F#**<br />
``` F#
abstract Warning : 
        message : string * 
        tags : string[] -> unit 

```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Message to be recorded.</dd><dt>tags</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />Tags to be appended to this record.</dd></dl>

## See Also


#### Reference
[IChronicle Interface](T_NChronicle_Core_Interfaces_IChronicle)<br />[Warning Overload](Overload_NChronicle_Core_Interfaces_IChronicle_Warning)<br />[NChronicle.Core.Interfaces Namespace](N_NChronicle_Core_Interfaces)<br />
