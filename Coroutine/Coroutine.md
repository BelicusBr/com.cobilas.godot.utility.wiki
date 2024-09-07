# Coroutine Class
## Definition
__Namespace__: Cobilas.GodotEngine.Utility \
 \
Represents a coroutine process.
```c#
public sealed class Coroutine : IEnumerable, IDisposable
```
__Inheritance__: [Object](https://learn.microsoft.com/en-us/dotnet/api/system.object?view=netframework-4.7.2) > Coroutine \
__Implements__: [IEnumerable](https://learn.microsoft.com/en-us/dotnet/api/system.collections.ienumerable?view=netframework-4.7.2), [IDisposable](https://learn.microsoft.com/en-us/dotnet/api/system.idisposable?view=netframework-4.7.2)

# Constructors
| Constructor                                           | Description                                             |
| ----------------------------------------------------- | ------------------------------------------------------- |
| [Coroutine(IEnumerator, string)](Coroutine.Coroutine) | starts an instance of a represents a coroutine process. |

# Properties
| Property | Description |
|--|--|
| ID | Returns the ID of the coroutine. |
| IsRunning | Returns `true` if the process is running. Returns `false` if the process has terminated. |
| IsCancellationRequested | Returns `true` if the process was canceled. Returns `false` if the process was not canceled. |

# Methods
| Method                | Description                                                                                              |
| --------------------- | -------------------------------------------------------------------------------------------------------- |
| Cancel()              | When called it will cancel the coroutine.                                                                |
| CancelAfter(TimeSpan) | When called, it will cancel the coroutine after the time defined in the parameter.                       |
| CancelAfter(int)      | When called, it will cancel the coroutine after the time defined in the parameter.                       |
| Dispose()             | Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. |

# Explicit Interface Implementations
| Method | Description |
|---|---|
| [IEnumerable.GetEnumerator()](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1.system-collections-ienumerable-getenumerator?view=netframework-4.7.2#system-collections-generic-list-1-system-collections-ienumerable-getenumerator) | Returns an enumerator that iterates through a collection. |

### Applies to
| Product        | Versions        |
| -------------- | --------------- |
| Godot          | 3.5             |
| .NET Framework | 4.7.2 or higher |
| .NET Standard  | 2.1 or higher   |
| Package        | 1.0.0 or higher |
