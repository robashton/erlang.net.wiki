Option 1: Use nix.
===

There is a shell.nix in the root of the project that'll bring in everything required

- rebar3 compile
- rebar3 eunit

Option 2: Install stuff like a pleb
===

You will need

- Erlang (OTP21+ probably)
- .NET 5.0.0 (SDK + Runtime)
- gcc/etc (build-essentials)

I have absolutely no idea what it would take to make this work on Windows, feel free to send me a pull request if you do.