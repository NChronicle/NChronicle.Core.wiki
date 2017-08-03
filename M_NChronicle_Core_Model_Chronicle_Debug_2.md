# Chronicle.Debug Method (String, String[])
 

Record a [Debug](T_NChronicle_Core_Model_ChronicleLevel) level message with the specified *tags*.

**Namespace:**&nbsp;[NChronicle.Core.Model](N_NChronicle_Core_Model)<br />**Assembly:**&nbsp;NChronicle.Core (in NChronicle.Core.dll) Version: 1.0.3.0 (1.0.3.0)

## Syntax

**C#**<br />
``` C#
public void Debug(
	string message,
	params string[] tags
)
```

**VB**<br />
``` VB
Public Sub Debug ( 
	message As String,
	ParamArray tags As String()
)
```

**F#**<br />
``` F#
abstract Debug : 
        message : string * 
        tags : string[] -> unit 
override Debug : 
        message : string * 
        tags : string[] -> unit 
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Message to be recorded.</dd><dt>tags</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />Tags to be appended to this record.</dd></dl>

#### Implements
[IChronicle.Debug(String, String[])](M_NChronicle_Core_Interfaces_IChronicle_Debug_2)<br />

## See Also


#### Reference
[Chronicle Class](T_NChronicle_Core_Model_Chronicle)<br />[Debug Overload](Overload_NChronicle_Core_Model_Chronicle_Debug)<br />[NChronicle.Core.Model Namespace](N_NChronicle_Core_Model)<br />
