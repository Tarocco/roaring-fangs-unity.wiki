## Animation Editor
In Unity, the option to enable or disable various options can be found under `Window > Animation Helper`
#### Sticky Properties
Track changes made to hierarchy path and renaming of objects with animation properties.
#### Additional Improvements
Fix for a bug where renaming a property in the animation editor erroneously prepends an extra `/` to the last element of its path.
## Scene Hierarchy
#### Tracking Changes to Hierarchy in the Unity Editor
The `EditorHelper.HierarchyObjectPathChanged` event fires whenever there was a change to the scene hierarchy. **Note: this only works in the editor while not playing.**
## Inspector Editor
#### Integrated Support for Object Properties
You can write a full property (VS shortcut `propfull`) with `get`/`set` accessors corresponding to a backing field of the same type for support with Unity's serialization. Use `SerializeField` and `AutoProperty` attributes on the backing field of the property to associate it with a given property. Fields prefixed with underscores will by default be associated with the property of the name trimmed of underscores, avoiding the need to always specify the property name in the attribute. Optionally, `AutoPropertyAttribute` can be applied the property instead of the backing field.


In order for `RoaringFangs.Attributes.AutoPropertyAttribute` to work, **your class must implement `UnityEngine.ISerializationCallbackReceiver` and call 
`EditorUtilities.OnBeforeSerializeAutoProperties(this)` from its `void OnBeforeSerialize()` method.**

###### _Example_
```csharp
using UnityEngine;
using RoaringFangs.Attributes;
using RoaringFangs.Editor; // No #if UNITY_EDITOR required

public class AudioExample : MonoBehaviour, ISerializationCallbackReceiver
{
    [SerializeField]
    [AutoProperty]
    private float _InputGain = 1f;
    public float InputGain
    {
        get { return _InputGain; }
        private set { _InputGain = Mathf.Max(0.0f, value); }
    }

    [SerializeField]
    [AutoProperty]
    [Delayed]
    private int _ChannelBufferSize = 1024;
    public int ChannelBufferSize
    {
        get { return _ChannelBufferSize; }
        set
        {
            _ChannelBufferSize = Mathf.Clamp(value, 0, 16384);
            AllocateChannelBuffers();
        }
    }

    private void AllocateChannelBuffers()
    {
        // Etc.
    }

    public void OnBeforeSerialize()
    {
        EditorUtilities.OnBeforeSerializeAutoProperties(this);
    }

    public void OnAfterDeserialize()
    {
    }
}
```