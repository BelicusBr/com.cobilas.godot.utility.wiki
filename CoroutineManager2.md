# CoroutineManager Class
## Definition
__Namespace__: Cobilas.GodotEngine.Utility \
 \
The `CoroutineManager` class is responsible for creating and managing coroutines for godot.
```c#
[RunTimeInitializationClass(nameof(CoroutineManager))]
public class CoroutineManager : Node
```
__Inheritance__: [Node](https://docs.godotengine.org/en/3.5/classes/class_node.html) > CoroutineManager \
__Attributes__: RunTimeInitializationClass \
__Applies__
- Godot 3.5 or higher
- .NET Framework 4.7.2 or higher
- .NET Standard 2.1 or higher

# Methods
| Method | Description |
|---|---|
| [StartCoroutine(IEnumerator)](CoroutineManager/CoroutineManager.StartCoroutine.md) | Starts a collating process from an [IEnumerator](https://learn.microsoft.com/en-us/dotnet/api/system.collections.ienumerator?view=netframework-4.7.2). |
| StopCoroutine(Coroutine) | Ends a coroutine process from an open coroutine. |
| StopAllCoroutines() | Ends all open Coroutines. |
| GenID() | Generates an ID to be used in a coroutine. |