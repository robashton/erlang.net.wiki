One of the most core aspects of Erlang is the concept of lightweight processes that are cheap to create, and then the ability to send messages between them.

For this, the Process class exists in the Erlang namespace and looks a little something like this.

```csharp
   Pid pid = Process.Start((ctx) => 
                 ctx.Receive<String>((ctx, msg) => {
                   Console.WriteLine("Got a message: " + msg);
                   return ctx.Finish("ok");
                 });
              );
    Erlang.Send(pid, "Hi");
```

In this above example, we spin up a process which blocks until it receives a message, at which point it logs the message and then terminates the process. We then send a message to that pid from the parent and that just happens.

We could happily keep this process going and stick some logic in it if we felt like it

```csharp
void Example() {
   Pid pid = Process.Start((ctx) => 
                 ctx.Receive<Object>(ReceiveLoop)
              );
    Erlang.Send(pid, Tuple.Create("msg", "hi"));
    Erlang.Send(pid, Tuple.Create("msg", "hi again"));
    Erlang.Send(pid, Tuple.Create("cmd", "bye");
}

ReceiveLoop(Process ctx, Object msg) {
  switch(msg) {
   case Tuple<String, String> t when t.Item1 == "msg":
     Console.WriteLine(t.Item2);
     return ctx.Receive<Object>(ReceiveLoop); 
   case Tuple<String, String> t when t.Item1 == "cmd":
     Console.WriteLine("quitting");
     return ctx.Finish("ok");
   }
}

```

Here, we will keep looping and receiving messages until the tuple ( "cmd", "bye") is sent, so the output of the program will be

- "hi"
- "hi again"
- "quitting"

Nothing is stopping us from passing in state to our receive loop and doing something more useful..

```csharp
void Example() {
   Pid pid = Process.Start((ctx) => 
                 ctx.Receive<Object>((ctx, cmd) => ReceiveLoop(ctx, cmd, 0))
              );
    Erlang.Send(pid, Tuple.Create("add", 5));
    Erlang.Send(pid, Tuple.Create("sub", 2));
    Erlang.Send(pid, Tuple.Create("mul", 5));
    Erlang.Send(pid, "print");
    Erlang.Send(pid, "quit");
}

ReceiveLoop(Process ctx, Object msg, int value) {
  switch(msg) {
   case Tuple<String, Int> t when t.Item1 == "add":
     return ctx.Receive<Object>((ctx, msg) => ReceiveLoop(ctx, msg, value + t.Item2); 
   case Tuple<String, Int> t when t.Item1 == "sub":
     return ctx.Receive<Object>((ctx, msg) => ReceiveLoop(ctx, msg, value - t.Item2);
   case Tuple<String, Int> t when t.Item1 == "mul":
     return ctx.Receive<Object>((ctx, msg) => ReceiveLoop(ctx, msg, value * t.Item2);
   case "print":
     Console.WriteLine("Value is " + value.ToString());
     return ctx.Receive<Object>((ctx, msg) => ReceiveLoop(ctx, msg, value);
   case "quit":
     return ctx.Finish("ok");
   }
}
```

Oh the possibilities..