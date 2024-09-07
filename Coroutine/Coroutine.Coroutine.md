# [Coroutine](Coroutine) Constructors
## Definition
__Namespace__: Cobilas.GodotEngine.Utility \
\
Initializes a new instance of the [Coroutine](Coroutine) class.
## Overloads
| Constructor                    | Description                                                          |
| ------------------------------ | -------------------------------------------------------------------- |
| Coroutine(IEnumerator, string) | Starts an instance of a represents a [coroutine](Coroutine) process. |
## Coroutine(IEnumerator, string)
\
Starts an instance of a represents a [coroutine](Coroutine) process. \
#### Parameters
**`enumerator`** [IEnumerable](https://learn.microsoft.com/en-us/dotnet/api/system.collections.ienumerator?view=netframework-4.7.2) This parameter will receive the return value of a method where the return is specified as yield. \

**`iD`** [string]([String Class (System) | Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/api/system.string?view=netframework-4.7.2)) A unique id that identifies the coroutine. 
#### Exceptions
[ArgumentNullException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=netframework-4.7.2)
**`enumerator`** is **`null`** \
**`iD`** is **`null`**
### Examples

Here is an example of object instance and usage of the object without the CoroutineManager. \

```c#
using Godot;
using System;
using Cobilas.GodotEngine.Utility;

public class Program {
	public static void Main() {
		Coroutine coroutine = new coroutine(PrintTimer(), CoroutineManager.GenID());
		coroutine.SetStatus(true);
		IEnumerator enum = (coroutine as IEnumerable).GetEnumerator();
		bool init = false;
		DateTime time = DateTime.Now;
		TimeSpan delay = enum.Current is not IYieldCoroutine wait ? TimeSpan.Zero : wait.Delay;
		
		while(coroutine.IsRunning) {
            if (coroutine.IsCancellationRequested) {
                coroutine.SetStatus(false);
                continue;
            }
			TimeSpan delay = enumerator.Current is not IYieldCoroutine wait ? TimeSpan.Zero : wait.Delay;
			bool res = true;
            if (!init) {
                res = enum.MoveNext();
                init = true;
            } else if (DateTime.Now > time + delay)
                if (res = enum.MoveNext())
                    time = DateTime.Now;
            coroutine.SetStatus(res);
		}
	}

	public static IEnumerable PrintTimer() {
		for (int I = 0; I < 1000; I++) {
			GD.Print("Index:", I);
			yield return new FixedRunTimeSecond(.25f);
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
