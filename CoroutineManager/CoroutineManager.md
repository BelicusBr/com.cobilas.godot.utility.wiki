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
__Attributes__: RunTimeInitializationClass

### IYield Classes
- RunTimeSecond is a framework that allows you to delay your coroutine in seconds. This class inherits `IYieldUpdate`.
- FixedRunTimeSecond is a framework that allows you to delay your coroutine in seconds. This class inherits `IYieldFixedUpdate`.
- IYieldUpdate is an interface that allows the coroutine to run in the `_Process(float)` function.
- IYieldFixedUpdate is an interface that allows the coroutine to run in the `_PhysicsProcess(float)` function.
- IYieldVolatile is an interface that allows the coroutine to run in the `Process(float)` or `_PhysicsProcess(float)` function.
- IYieldCoroutine is the base interface for Yield interfaces.

# Methods
| Method                                                         | Description                                                                                                                                            |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [StartCoroutine(IEnumerator)](CoroutineManager.StartCoroutine) | Starts a collating process from an [IEnumerator](https://learn.microsoft.com/en-us/dotnet/api/system.collections.ienumerator?view=netframework-4.7.2). |
| [StopCoroutine(Coroutine)](CoroutineManager.StopCoroutine)     | Ends a coroutine process from an open coroutine.                                                                                                       |
| [StopAllCoroutines()](CoroutineManager.StopAllCoroutines)      | Ends all open Coroutines.                                                                                                                              |
| [GenID()](CoroutineManager.GenID)                              | Generates an ID to be used in a coroutine.                                                                                                             |

### Applies to
| Product        | Versions        |
| -------------- | --------------- |
| Godot          | 3.5             |
| .NET Framework | 4.7.2 or higher |
| .NET Standard  | 2.1 or higher   |
| Package        | 1.0.0 or higher |
