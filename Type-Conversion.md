The various examples so far have had applications return an *Object* from the Start function, and optionally take in arbitrary types as arguments, this works because Erlang.NET automatically converts Erlang data types into dotnet types and vice versa when performing these calls.

Erlang.NET performs the following conversions:

*From Erlang to .NET*

- tuple() -> Data.Tuple
- list() -> String or List<T> (as specified)
- atom() -> String or Atom (Atom by default, or String if specified)
- binary() -> byte[]
- map() -> C# Records (but only if specified)

*From .NET to Erlang*

- Data.Tuple -> tuple()
- List<T> -> list()
- Atom -> atom()
- String -> list()
- byte[] -> binary()
- C# record -> map()

What do we mean by specifying? Well our app *could* look like this

```csharp
public class MyApp : IApp<String> {
  public Object Start(String name) { return null; }
}
```

And we could invoke this either with

```erlang
dotnet:run_app_from_assembly("MyApp.dll", "Acme.MyApp", "foo");
```

Or indeed as

```erlang
dotnet:run_app_from_assembly("MyApp.dll", "Acme.MyApp", foo);
```

Both of these will result in a string being passed into the Start function.

We *could* specify that we want an Atom

```csharp
public class MyApp : IApp<Atom> {
  public Object Start(Atom name) { return null; }
}
```

In which point, the version with the string list will just crash because the wrong type is being passed in.

We could also just not specify at all, at which point we'd have to use introspection to work out what we've been given

```csharp
public class MyApp : IApp<Object> {
  public Object Start(Object name) { 
    if (name is Atom) { }
  }
}
```

We can also skip the automatic side of this entirely and just get the term directly and do our own conversion

```csharp
public class MyApp : IApp<ErlNifTerm> {
  public Object Start(ErlNifTerm term) { 
    String name = Erlang.Coerce<String>(term);
    return "Hello " + name;
  }
}
```

Under the hood this is what the runtime is doing anyway, so this should be avoided unless strictly necessary. These *ErlNifTerm*s should not be stored anywhere or kept in between calls into dotnet, or *bad things will happen*.

Ditto the other direction

```csharp
  ErlNifTerm t = Erlang.ExtractAuto("Hello");
```

But *please* don't use this unless you really know what you're doing.

There are some rules the runtime follows and some additional types that it special cases:

## From Erlang to Dotnet

- If a type is specified by the dotnet code (IApp<Targs>) then the runtime will do its utmost best to convert the Erlang type into that argument type, and fail the call otherwise
- If a type is not specified by the dotnet code (IApp<Object>), then the runtime will inspect the Erlang term and work out what the appropriate type should be - pattern matching can then be used to cast it in the dotnet code
- If the type specified is the special type *ErlNifTerm* then *no conversion will take place*, this term is valid only for the duration of the current call and it is expected that the user will extract the data they need during that call

## From Dotnet to Erlang

- If the type returned/passed in by the dotnet code is *ErlNifTerm* then no conversion is required, it will be returned *as is*
- If the type specified/passed in by the dotnet code is anything else, the runtime will work out the best way to convert it over to Erlang

There are several built-in types that Erlang.NET provides that get special handling in these rules

- Atom: This represents an Erlang Atom, and is castable to/from String. Passed to Erlang this will yield an Atom being created
- Pid: This represents an Erlang Pid, these are only created by Erlang, but can be passed into dotnet and used in future calls
- ErlNifTerm: This represents an actual term in Erlang, and is only valid for a single call into dotnet - these are commonly passed into the system from Erlang but there *are* ways of constructing them using the Erlang.NET API. This is special low level stuff and should be avoided.