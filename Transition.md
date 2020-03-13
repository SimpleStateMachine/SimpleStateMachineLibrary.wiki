## Сontent
* [Create](#Create)
* [Get](#Get)
* [Delete](#Delete)
* [Invoke](#Invoke)

## Create
You can add transition set states object or states name
```C#
//Throw exeption if transition already exist
Transition transition1 = stateMachine.AddTransition("Transition1", state1, state2);
Transition transition1 = stateMachine.AddTransition("Transition1", "state1", state2);
Transition transition1 = stateMachine.AddTransition("Transition1", state1, "state2");
Transition transition1 = stateMachine.AddTransition("Transition1", "state1", "state2");

//Return null if transition already exist
Transition transition1 = stateMachine.TryAddTransition(out bool result, "Transition1", state1, state2);
Transition transition1 = stateMachine.TryAddTransition(out bool result, "Transition1", "state1", state2);
Transition transition1 = stateMachine.TryAddTransition(out bool result, "Transition1", state1, "state2");
Transition transition1 = stateMachine.TryAddTransition(out bool result, "Transition1", "state1", "state2");
```

You can add transition from this state
```C#
//Throw exeption if transition already exist
Transition transition1 = state1.AddTransitionFromThis("Transition1", state2);
Transition transition1 = state1.AddTransitionFromThis("Transition1", "state2");

//Return null if transition already exist
Transition transition1 = state1.TryAddTransitionFromThis(out bool result, "Transition1", state2);
Transition transition1 = state1.TryAddTransitionFromThis(out bool result, "Transition1", "state2");
```

You can add transition to this state
```C#
//Throw exeption if transition already exist
Transition transition1 = state2.AddTransitionToThis("Transition1", state1);
Transition transition1 = state2.AddTransitionToThis("Transition1", "state1");

//Return null if transition already exist
Transition transition1 = state2.TryAddTransitionToThis(out bool result, "Transition1", state1);
Transition transition1 = state2.TryAddTransitionToThis(out bool result, "Transition1", "state1");
```

## Get
```C#
//Throw exeption if transition not found
Transition transition1 = stateMachine.GetTransition("Transition1");

//Return null if transition not found
Transition transition1 = stateMachine.TryGetTransition("Transition1", out bool result);
```

You can get all transitions from this state

```C#
//From state machine

//Throw exeption if transitions not found
Dictionary<string, Transition> transitions = stateMachine.GetTransitionsFromState(state1);
Dictionary<string, Transition> transitions = stateMachine.GetTransitionsFromState("State1");

//Return empty dictionary if transitions not found
Dictionary<string, Transition> transitions = stateMachine.TryGetTransitionsFromState(state1, out bool result);
Dictionary<string, Transition> transitions = stateMachine.TryGetTransitionsFromState("State1", out bool result);

//From state

//Throw exeption if transitions not found
Dictionary<string, Transition> transitions = state1.GetTransitionsFromThis();

//Return empty dictionary if transitions not found
Dictionary<string, Transition> transitions = state1.TryGetTransitionsFromThis(out bool result);
```

You can get all transitions to this state

```C#
//From state machine

//Throw exeption if transitions not found
Dictionary<string, Transition> transitions = stateMachine.GetTransitionsToState(state2);
Dictionary<string, Transition> transitions = stateMachine.GetTransitionsToState("State2");

//Return empty dictionary if transitions not found
Dictionary<string, Transition> transitions = stateMachine.GetTransitionsToState(state2, out bool result);
Dictionary<string, Transition> transitions = stateMachine.GetTransitionsToState("State2", out bool result);

//From state

//Throw exeption if transitions not found
Dictionary<string, Transition> transitions = state2.GetTransitionsToThis();

//Return empty dictionary if transitions not found
Dictionary<string, Transition> transitions = state2.TryGetTransitionsToThis(out bool result);
```
 
            

## Delete
### Delete with name
```C#
 //Throw exeption if transition not found
stateMachine.DeleteTransition("Transition1");

stateMachine.TryDeleteTransition("Transition1");
```
### Delete with object
```C#

//Throw exeption if transition not found
stateMachine.DeleteTransition(transition1);

stateMachine.TryDeleteTransition(transition1);

//Throw exeption if transition already delete from state machine
transition1.Delete();

transition1.TryDelete(out bool result);
```

## Entry
Triggered on transition from state. You can set many action for one transition
### Action Syntax
```C#
void ActionOnInvoke(Transition transition, Dictionary<string, object> parameters)
{

}
```
### Add action
```C#

//From State

Transition transition1 = stateMachine.AddTransition("Transition1", state1, state2, ActionOnInvoke);
Transition transition1 = stateMachine.AddTransition("Transition1", "state1", state2, ActionOnInvoke);
Transition transition1 = stateMachine.AddTransition("Transition1", state1, "state2", ActionOnInvoke);
Transition transition1 = stateMachine.AddTransition("Transition1", "state1", "state2", ActionOnInvoke);

Transition transition1 = stateMachine.TryAddTransition(out bool result, "Transition1", state1, state2, ActionOnInvoke);
Transition transition1 = stateMachine.TryAddTransition(out bool result, "Transition1", "state1", state2, ActionOnInvoke);
Transition transition1 = stateMachine.TryAddTransition(out bool result, "Transition1", state1, "state2", ActionOnInvoke);
Transition transition1 = stateMachine.TryAddTransition(out bool result, "Transition1", "state1", "state2", ActionOnInvoke);

//From this state

Transition transition1 = state1.AddTransitionFromThis("Transition1", state2, ActionOnInvoke);
Transition transition1 = state1.AddTransitionFromThis("Transition1", "state2", ActionOnInvoke);

Transition transition1 = state1.TryAddTransitionFromThis(out bool result, "Transition1", state2, ActionOnInvoke);
Transition transition1 = state1.TryAddTransitionFromThis(out bool result, "Transition1", "state2", ActionOnInvoke);

//To this state

Transition transition1 = state2.AddTransitionToThis("Transition1", state1, ActionOnInvoke);
Transition transition1 = state2.AddTransitionToThis("Transition1", "state1", ActionOnInvoke);

Transition transition1 = state2.TryAddTransitionToThis(out bool result, "Transition1", state1, ActionOnInvoke);
Transition transition1 = state2.TryAddTransitionToThis(out bool result, "Transition1", "state1", ActionOnInvoke);
```

## Invoke

```C#

state.StateMachine.InvokeTransition("Transition1");

state.StateMachine.InvokeTransition(transition1);

transition1.Invoke();
```


