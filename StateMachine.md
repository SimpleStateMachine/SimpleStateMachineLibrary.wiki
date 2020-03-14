## Сontent
* [Import](#Import)
* [Export](#Export)
* [Logging](#Logging)

### Import
You can import state machine to xml
```C#
StateMachine stateMachine = StateMachine.FromXDocument("fileName.xml");

StateMachine stateMachine = new StateMachine("fileName.xml");
```

### Export
You can export state machine to xml

```C#
stateMachine.ToXDocument(filePath);
```
### Logging