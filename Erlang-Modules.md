Let's talk about IO.

Opening file handles, sockets, processes... these actions are fraught with danger. In general, in Erlang, this sort of operation will involve wrapping a handle in a process linked to the parent and the philosophy is that if you, a process, encounter an unexpected condition that the safest thing to do is crash out and allow OTP to clear up those handles.

If we start doing IO using the .NET API then we're breaking out of that safety net.

It makes sense therefore to use the Erlang modules for these things if we can.

Every single Erlang module is available under *Erlang.Modules*, converted from *snake_case* into *PascalCase* and doing all of automatic conversion from .NET types to Erlang types (although creating ErlNifTerms manually and passing these in is absolutely supported).

```csharp
var result = Erlang.Modules.File.WriteFile("foo.txt",  Encoding.ASCII.GetBytes("file content"));
```

Would map to the erlang call

```erlang
Result = file:write_file("foo.txt", << "file content" >>).
```

Because of the automatic conversion, we can call pretty much any module in Erlang and the right thing will happen. How about opening a handle to something?

```csharp
var result = (Tuple<Atom, Pid>)Erlang.Modules.File.Open("file.txt", new object[] { new Atom("write") } );
Erlang.Modules.File.Write(result.Item2, Encoding.ASCII.GetBytes("a line of text\n");
Erlang.Modules.File.Close(result.Item2);
```
Now, what if we do something stupid like

```csharp
var result = (Tuple<Atom, Pid>)Erlang.Modules.File.Open("file.txt", new object[] { new Atom("write") } );
Erlang.Modules.File.Write(result.Item2, Encoding.ASCII.GetBytes("a line of text\n");
throw new Exception("lol");
```

Our process goes pop, and everything that process owned goes pop so the file handle goes bye bye. 

Obviously it's not intended that production applications use these dynamic wrappers directly, but they provide a good starting point for wrapping them up in a sensible C# class or two.

