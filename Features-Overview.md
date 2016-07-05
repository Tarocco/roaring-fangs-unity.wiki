## Improvements
### Animation Editor
In Unity, the option to enable or disable various options can be found under `Window > Animation Helper`
##### Sticky Properties
Track changes made to hierarchy path and renaming of objects with animation properties.
##### Additional Improvements
Fix for a bug where renaming a property in the animation editor erroneously prepends an extra `/` to the last element of its path.
### Scene Hierarchy
##### Tracking Changes to Hierarchy in the Unity Editor
The `EditorHelper.HierarchyObjectPathChanged` event fires whenever there was a change to the scene hierarchy. **Note: this only works in the editor while not playing.**
### Inspector Editor
##### Integrated Support for Object Properties
You can write a full property (VS shortcut `propfull`) with `get`/`set` accessors corresponding to a backing field of the same type with Unity inspector editor invocation, including Undo/Redo support and delayed editor property fields. Use `SerializeField` and `AutoPropertyField` on the backing field of the property to associate it with a given property. Fields prefixed with underscores, `AutoPropertyAttribute` will automatically be associated with the property of the same name trimmed of underscores, avoiding the need to specify the property name in the attribute.

###### _Example_
```csharp
[SerializeField]
[AutoProperty]
private float _InputGain = 1f;
public float InputGain
{
    get { return _InputGain; }
    private set { _InputGain = value; }
}

[SerializeField]
[AutoProperty(Delayed = true)]
private int _ChannelBufferSize = 1024;
public int ChannelBufferSize
{
    get { return _ChannelBufferSize; }
    set { _ChannelBufferSize = Mathf.Clamp(value, 0, 16384); }
}
```
## Utilities