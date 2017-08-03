# Chronicle Class
 

NChronicle container for primary recording methods.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;NChronicle.Core.Model.Chronicle<br />
**Namespace:**&nbsp;[NChronicle.Core.Model](N_NChronicle_Core_Model)<br />**Assembly:**&nbsp;NChronicle.Core (in NChronicle.Core.dll) Version: 1.0.3.0 (1.0.3.0)

## Syntax

**C#**<br />
``` C#
public class Chronicle : IChronicle
```

**VB**<br />
``` VB
Public Class Chronicle
	Implements IChronicle
```

**F#**<br />
``` F#
type Chronicle =  
    class
        interface IChronicle
    end
```

The Chronicle type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>[Chronicle](M_NChronicle_Core_Model_Chronicle__ctor)</td><td>
Create Chronicle configured with the NChronicle base configuration.</td></tr></table>&nbsp;
<a href="#chronicle-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>[ClearTags](M_NChronicle_Core_Model_Chronicle_ClearTags)</td><td>
Clear all persisted tags, appending no extra tags to records made via this instance. Clear all persisted tags, appending no extra tags to records made via this instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>[Critical(Exception, String[])](M_NChronicle_Core_Model_Chronicle_Critical)</td><td>
Record a [Critical](T_NChronicle_Core_Model_ChronicleLevel) level <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> with the specified *tags*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>[Critical(String, String[])](M_NChronicle_Core_Model_Chronicle_Critical_2)</td><td>
Record a [Critical](T_NChronicle_Core_Model_ChronicleLevel) level message with the specified *tags*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>[Critical(String, Exception, String[])](M_NChronicle_Core_Model_Chronicle_Critical_1)</td><td>
Record a [Critical](T_NChronicle_Core_Model_ChronicleLevel) level message and <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> with the specified *tags*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>[Debug(Exception, String[])](M_NChronicle_Core_Model_Chronicle_Debug)</td><td>
Record a [Debug](T_NChronicle_Core_Model_ChronicleLevel) level exception with the specified *tags*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>[Debug(String, String[])](M_NChronicle_Core_Model_Chronicle_Debug_2)</td><td>
Record a [Debug](T_NChronicle_Core_Model_ChronicleLevel) level message with the specified *tags*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>[Debug(String, Exception, String[])](M_NChronicle_Core_Model_Chronicle_Debug_1)</td><td>
Record a [Debug](T_NChronicle_Core_Model_ChronicleLevel) level message and <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> with the specified *tags*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is equal to the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>[Finalize](M_NChronicle_Core_Model_Chronicle_Finalize)</td><td>
Destructor for this Chronicle instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as a hash function for a particular type.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>[Info(Exception, String[])](M_NChronicle_Core_Model_Chronicle_Info)</td><td>
Record a [Info](T_NChronicle_Core_Model_ChronicleLevel) level <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> with the specified *tags*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>[Info(String, String[])](M_NChronicle_Core_Model_Chronicle_Info_2)</td><td>
Record a [Info](T_NChronicle_Core_Model_ChronicleLevel) level message with the specified *tags*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>[Info(String, Exception, String[])](M_NChronicle_Core_Model_Chronicle_Info_1)</td><td>
Record a [Info](T_NChronicle_Core_Model_ChronicleLevel) level message and <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> with the specified *tags*.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>[PersistTags](M_NChronicle_Core_Model_Chronicle_PersistTags)</td><td>
Append specified *tags* to all records made via this instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>[Success(Exception, String[])](M_NChronicle_Core_Model_Chronicle_Success)</td><td>
Record a [Success](T_NChronicle_Core_Model_ChronicleLevel) level <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> with the specified *tags*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>[Success(String, String[])](M_NChronicle_Core_Model_Chronicle_Success_2)</td><td>
Record a [Success](T_NChronicle_Core_Model_ChronicleLevel) level message with the specified *tags*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>[Success(String, Exception, String[])](M_NChronicle_Core_Model_Chronicle_Success_1)</td><td>
Record a [Success](T_NChronicle_Core_Model_ChronicleLevel) level message and <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> with the specified *tags*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>[Warning(Exception, String[])](M_NChronicle_Core_Model_Chronicle_Warning)</td><td>
Record a [Warning](T_NChronicle_Core_Model_ChronicleLevel) level <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> with the specified *tags*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>[Warning(String, String[])](M_NChronicle_Core_Model_Chronicle_Warning_2)</td><td>
Record a [Warning](T_NChronicle_Core_Model_ChronicleLevel) level message with the specified *tags*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>[Warning(String, Exception, String[])](M_NChronicle_Core_Model_Chronicle_Warning_1)</td><td>
Record a [Warning](T_NChronicle_Core_Model_ChronicleLevel) level message and <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> with the specified *tags*.</td></tr></table>&nbsp;
<a href="#chronicle-class">Back to Top</a>

## See Also


#### Reference
[NChronicle.Core.Model Namespace](N_NChronicle_Core_Model)<br />
