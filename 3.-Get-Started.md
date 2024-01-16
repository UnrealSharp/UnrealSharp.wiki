## Declare new types

Making new types is straight-forward and follows the macro names for Unreal Engine's C++ API.

### Class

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

### Struct

```
using UnrealSharp.Attributes;

namespace MyNameSpace;

[UStruct]
public struct MyStruct
{

}
```

### Enum

```
using UnrealSharp.Attributes;

namespace MyNameSpace;

[UEnum]
public enum MyEnum
{

}
```

