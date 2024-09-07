# [CoroutineManager](CoroutineManager).GenID() Method
## Definition
__Namespace__: Cobilas.GodotEngine.Utility \
 \
Generates an ID to be used in a coroutine.

 ```c#
     public static string GenID()
 ```
 ## Returns
 [string](https://learn.microsoft.com/en-us/dotnet/api/system.string?view=netframework-4.7.2) \
 The method will return an ID in [string](https://learn.microsoft.com/en-us/dotnet/api/system.string?view=netframework-4.7.2) form.

 # Examples
 ```c#
 using Godot;
 using Cobilas.GodotEngine.Utility;

 namespace Test {
    public class ClassTest : Node {
        private Coroutine coroutine1;

        public override void _Ready() {
            coroutine1 = new Coroutine(Corroutine1(), CoroutineManager.GenID());
        }

        private IEnumerator Corroutine1() {
            GD.Print("Zé da manga");
            //When the return is null, by default the coroutine is executed as _Process().
            yield return null;
        }
    }
 }
 ```

### Applies to
| Product        | Versions        |
| -------------- | --------------- |
| Godot          | 3.5             |
| .NET Framework | 4.7.2 or higher |
| .NET Standard  | 2.1 or higher   |
| Package        | 1.0.0 or higher |
