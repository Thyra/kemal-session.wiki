**Coming in Version 0.2**

It is possible to create custom engines for kemal-session. To do so, you have to create a class that inherits from the abstract class `Session::Engine` defined in [src/kemal-session/engine.cr](https://github.com/Thyra/kemal-session/blob/master/src/kemal-session/engine.cr). This abstract class defines methods that your engine has to provide.

If you have created an engine class `MyEngine` you can tell kemal-session to use this new engine:
```crystal
Session.config.engine = MyEngine.new({option_for_your_engine: "value"})
```