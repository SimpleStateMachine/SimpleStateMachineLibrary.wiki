## Сontent
* [Create](#Create)
* [Import](#Import)
* [Export](#Export)
* [Logging](#Logging)

### Create
```C#
StateMachine stateMachine = new StateMachine();
```

### Import
You can import state machine to xml
```C#
StateMachine stateMachine = StateMachine.FromXDocument("fileName.xml");

StateMachine stateMachine = new StateMachine("fileName.xml");
```

### Export
You can export state machine to xml

```C#
stateMachine.ToXDocument("fileName.xml");
```
### Logging
For logging you need use ILogger [Create](https://github.com/SimpleStateMachine/SimpleStateMachineLibrary/wiki/Transition#Create)
```C#
//Example create logger
var loggerFactory = LoggerFactory.Create(builder => { builder.AddConsole().AddDebug().SetMinimumLevel(LogLevel.Debug); });

var logger = loggerFactory.CreateLogger<StateMachine>();


StateMachine stateMachine = new StateMachine(logger);

StateMachine stateMachine = StateMachine.FromXDocument("fileName.xml", logger);

StateMachine stateMachine = new StateMachine("fileName.xml", logger);
```