## Сontent
* [Create](#Create)
* [Get](#Get)
* [Delete](#Delete)
* [Entry](#Entry)
* [Exit](#Exit)

## Create
```C#
 //Throw exeption if state already exist
 State state1 = stateMachine.AddState("State1");

 //Return null if state already exist
 State state1 = stateMachine.TryAddState("State1", out bool result);
```