Simply calling an application that returns a fixed result is a bit boring, thankfully there is the type *IApp<TArgs>* which allows arguments to be passed into the Start function.

```csharp
public class AppWithArgs : IApp<String> {
   public Object Start(String name) {
     return "Hello " + name;  
   }
}
```

```erlang
 { ok, Result } = dotnet:run_app_from_assembly("MyApp.dll", "Acme.AppWithArgs", "Robert");
 %% Result = Hello Robert
```

Most of the types you'd want to pass from Erlang into dotnet will "just work", a complete list can be found [here](TypeConversion) but let's look at some examples.

### Pids

How about passing a Pid from Erlang into dotnet so we can send a message to it?

```csharp
public class AppWithArgs : IApp<Pid> {
   public Object Start(Pid listener) {
     Erlang.Send(listener, "hi");
     return null;
   }
}
```

```erlang
{ ok, _ } = dotnet:run_app_from_assembly("MyApp.dll", "AppWithArgs", self())
receive
  Msg -> io:format("~p~n", [ Msg ]) %% hi
end
```
A couple of things to note in that example:

- Pid is a special type that exists in the Erlang namespace, it can be held safely across calls to various functions and re-used from any process. 
- Null will automatically turn into the atom 'undefined' when it comes back to Erlang as that's the closest thing we have to it