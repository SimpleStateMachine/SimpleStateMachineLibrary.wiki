## Сontent
* [Create](#Create)
* [Import](#Import)
* [Export](#Export)
* [Logging](#Logging)
* [OnChangeState](#OnChangeState)
* [CurrentState](#CurrentState)
* [PreviousState](#PreviousState)
* [CurrentTransition](#CurrentTransition)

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
For logging you need use ILogger
```C#
//Example create logger
var loggerFactory = LoggerFactory.Create(builder => { builder.AddConsole().AddDebug().SetMinimumLevel(LogLevel.Debug); });

var logger = loggerFactory.CreateLogger<StateMachine>();


StateMachine stateMachine = new StateMachine(logger);

StateMachine stateMachine = StateMachine.FromXDocument("fileName.xml", logger);

StateMachine stateMachine = new StateMachine("fileName.xml", logger);
```

### OnChangeState
Triggered after entry to new state.
#### Action Syntax
```C#
 void ActionOnChangeState(State stateFrom, State stateTo)
 {

 }
```
#### Add action
```C#
stateMachine.OnChangeState(ActionOnChangeState);
```


### CurrentState
You can get current state or it name
```C#
State currentState = StateMachine.CurrentState;

string currentStateName = StateMachine.CurrentStateName;
```

### PreviousState
You can get previus state or it name
```C#
State previus State = StateMachine.PreviousState;

string previusStateName = StateMachine.PreviousStateName;
```

### CurrentTransition
You can get current transition or it name
```C#
Transition currentTransition= StateMachine.CurrentTransition;

string currentTransitionName= StateMachine.CurrentTransitionName;
```