## Make classes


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

Text outside of code

