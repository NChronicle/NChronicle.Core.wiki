# NChronicle.Configure Method 
 

Configure all new and existing [Chronicle](T_NChronicle_Core_Model_Chronicle) instances with the specified options and [IChronicleLibrary](T_NChronicle_Core_Interfaces_IChronicleLibrary)s.

**Namespace:**&nbsp;[NChronicle.Core](N_NChronicle_Core)<br />**Assembly:**&nbsp;NChronicle.Core (in NChronicle.Core.dll) Version: 1.0.3.0 (1.0.3.0)

## Syntax

**C#**<br />
``` C#
public static void Configure(
	ChronicleConfigurationDelegate configurationDelegate
)
```

**VB**<br />
``` VB
Public Shared Sub Configure ( 
	configurationDelegate As ChronicleConfigurationDelegate
)
```

**F#**<br />
``` F#
static member Configure : 
        configurationDelegate : ChronicleConfigurationDelegate -> unit 

```


#### Parameters
&nbsp;<dl><dt>configurationDelegate</dt><dd>Type: [NChronicle.Core.Delegates.ChronicleConfigurationDelegate](T_NChronicle_Core_Delegates_ChronicleConfigurationDelegate)<br />A function to set [NChronicle](T_NChronicle_Core_NChronicle) configuration.</dd></dl>

## See Also


#### Reference
[NChronicle Class](T_NChronicle_Core_NChronicle)<br />[NChronicle.Core Namespace](N_NChronicle_Core)<br />
