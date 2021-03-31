We can actually build our entire application in Erlang.NET.

In our Erlang application, we'd just do something like this

```erlang
-module(my_app).

-behaviour(application).

-export([ start/2, stop/1 ]).

start(_StartType, _Args) ->
  dotnet:run_app_from_assembly("Acme.dll", "Acme.MyApp").

stop(_State) ->
  ok.

```

And that could very well be the last line of actual Erlang we write. We can spin up as many processes and gen servers under a supervision tree in VB (or C#) as we like and have OTP manage our restarts and behaviour for us.

```csharp
Pid Supervisor.StartLink(String name, Func<SupervisorConfig>);
```
StartLink will return the pid of the created supervisor, provided a name and a callback responsible for setting up the config for that supervisor.

The SupervisorConfig constructor takes a restart strategy and an array of children.

```csharp
SupervisorConfig(SupervisionStrategy strategy, SupervisorChild[] children);
```

A SupervisorChild can either be a *SupervisorWorker*, or another *Supervisor*, and both of these have the same arguments in their constructors..

```csharp
SupervisorWorker(String id, Func<Pid>);
Supervisor(String id, Func<Pid>);
```

We can see where this is going. To create a Genserver under this supervision structure we'd simply

```csharp
new SupervisorWorker("my-child", () => GenServer.StartLink(() => new MyGenServer()))
```

Or indeed, call yet another

```csharp
new Supervisor("my-child", () => Supervisor.StartLink(() => new SupervisorConfig(...)))
```

We can nest these all we want, we can do it all inline if that's what makes sense or stick some of those callbacks into modules grouped by functionality. The code and behaviour maps pretty much directly to [Erlang Supervisors](https://erlang.org/doc/man/supervisor.html#start_link-3) so it's worth reading and understanding that.

