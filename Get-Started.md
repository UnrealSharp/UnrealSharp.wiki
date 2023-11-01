## Make classes

```[UClass()]
public class MyActorFromManaged : UnrealSharp.GlueGenerator.MyTestActor
{
    protected MyActorFromManaged(IntPtr NativePointer) : base(NativePointer)
    {
    }

    protected override bool ReactToHighNoon()
    {
        return base.ReactToHighNoon();
    }
}```