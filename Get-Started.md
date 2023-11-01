## Make new types

Making new types is straight-forward and follows the macro names for Unreal Engine's API.

### Declare New Class

```
using UnrealSharp.Attributes;
using UnrealSharp.Engine;

namespace MyNameSpace;

[UClass]
public class MyClass : Actor
{
    protected MyClass(IntPtr NativePointer) : base(NativePointer)
    {
        
    }
}
```

### Declare New Structs

```
using UnrealSharp.Attributes;

namespace MyNameSpace;

[UStruct]
public struct MyStruct
{

}
```

### Declare New Enums

```
using UnrealSharp.Attributes;

namespace MyNameSpace;

[UEnum]
public enum MyEnum
{

}
```

