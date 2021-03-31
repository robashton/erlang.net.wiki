One of the arguably more well known concepts in Erlang is that of the humble gen_server.

Put in simple terms, a gen server is a formalized way of wrapping a process around some state, and receiving messages that are either

1) Synchronous   (calls)
2) Asynchronous  (casts)
3) Notifications (infos)
4) Termination

Handling all of these is optional (well, as of a few versions ago anyway).

In Erlang, to start a gen-server, we register a module which has an 'init' callback which sets up the initial state, and then further calls to functions on that module (handle_info, handle_call, handle_cast, terminate, etc) are invoked for those message types if they exist.

In C#, to start a gen-sever, we register a callback *() =>* which will return an instance of a class, and if that class happens to implement some interfaces, then those functions will be invoked if a certain message type is invoked. Consider the following most basic example:

```csharp

public class GenApp : IApp {
  public Object Start() {
    return GenServer.StartLink(() => new MyCoolServer());
  }
}

public class MyCoolServer {}
```

We can launch this from Erlang quite handily

```erlang
{ ok, Pid } = dotnet:run_app_from_assembly("Acme.dll", "Acme.GenApp").
```

And that is that, we have a gen server running with a Pid and we have no way of interacting with it.

Let's add an interface to our cool server:

```csharp
public class MyCoolServer : IHandleInfo<String> {
  public HandleInfoResult HandleInfo(HandleInfoContext ctx, string msg) {
    Console.WriteLine(msg);
    return ctx.NoReply();
  }
}
```

```erlang
{ ok, Pid } = dotnet:run_app_from_assembly("Acme.dll", "Acme.GenApp"),

Pid ! "Hello",
Pid ! "Great",
Pid ! "Amazing".
```

Would result in the output

```bash
Hello
Great
Amazing
```
You'll note that the interface *IHandleInfo<>* is generic, and takes the message type we expect - this follows the standard rules on [type conversion](Type-Conversion), if we wanted to pattern match on the input instead of fixing it to a type.

```csharp
public class MyCoolServer : IHandleInfo<Object> {
  public HandleInfoResult HandleInfo(HandleInfoContext ctx, Object msg) {
    switch(msg) {
      case String s: 
        Console.WriteLine(s);
        break;
      case Tuple<Atom, String> t:
        Console.WriteLine(t.Item2);
        break;
    }
    return ctx.NoReply();
  }
}
```

```erlang
{ ok, Pid } = dotnet:run_app_from_assembly("Acme.dll", "Acme.GenApp"),

Pid ! "Hello",
Pid ! { ok, "Great"},
Pid ! { whatever, "Amazing" }.
```

Results in the same output as the last example. Obviously we can pass in maps and convert them to records, arbitrary tuples, binaries, pids, etc. The same then goes for calls and casts.

```csharp
public class MyCoolServer : IHandleCall<int> {
  private int total = 0;

  public HandleCallResult HandleCall(HandleCallContext ctx, int msg) {
    total += msg
    return ctx.Reply(total);
  }
}
```

```erlang
{ ok, Pid } = dotnet:run_app_from_assembly("Acme.dll", "Acme.GenApp"),

Result1 = gen_server:call(Pid, 1), %% 1
Result2 = gen_server:call(Pid, 5), %% 6
Result3 = gen_server:call(Pid, -3), %% 3

```

We can implement casts the same way, but they obviously don't return anything, being async (but because Erlang, they're at least in order)

```csharp
public class MyCoolServer : IHandleCast<int>, IHandleCall<Atom> {
  private int total = 0;

  public HandleCastResult HandleCast(HandleCastContext ctx, int msg) {
    total += msg
    return ctx.NoReply();
  }

  public HandleCallResult HandleCall(HandleCallContext ctx, Atom msg) {
     switch(msg) {
       "get": return ctx.Reply(total);
       "reset": total = 0; return ctx.Reply(new Atom("ok"));
     }
  }
}
```

```erlang
{ ok, Pid } = dotnet:run_app_from_assembly("Acme.dll", "Acme.GenApp"),

gen_server:cast(Pid, 1),
gen_server:cast(Pid, 5), 
gen_server:cast(Pid, -3),
Current = gen_server:call(Pid, get), %% 3
ok = gen_server:call(Pid, reset),
Current = gen_server:call(Pid, get). %% 0

```

It's safe to read and write those member variables because there is a single process allowed to operate over the data so it doesn't make any difference. Obviously if you somehow pass a reference of this class to something else and start playing with things out-of-process then that safety goes away (This is possible, but it's not documented because I don't want you to do it).

Anyway that's Genservers, you have the following types in play

- GenServer: Launcher for gen servers
- IHandleInfo<TMsg>: Defines a callback for handle_info callbacks
- IHandleCall<TMsg>: Defines a callback for handle_call
- IHandleCast<TMsg>: Defines a callback for handle_cast
- ITerminate: Defines a handler for shutdown

- HandleInfoContext/HandleCallContext/HandleCastContext: These are passed into the various callback, and methods on these contexts can be used to produce a valid return value.