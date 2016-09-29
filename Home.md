PSM - Python State Machine

### Descripción
This is a framework for defining state machines using Python.

Inputs to the state machine should be evaluated on transition states and outputs should be evaluated on states (Moore state machine).


### Structure
![Structure](https://github.com/omf/psm/blob/master/images/psm.png)

### Workflow
Every time StateMachine.run() is invoked:

    1. StateMachine runs the current state.
    2. If the result of the previous StateMechine execution current state is different from previous one, StateMachine invokes current State's _enter() method and, after that, invokes State's run() method.
    3. The State runs it's defined task (if any) and, after that, evaluates if a transition should be followed.
    4. Each StateTransition evaluates it's conditions and, if any of them evaluates to true, returns the next State.
    5. State returns the next State to StateMachine or itself if no StateTransition should be followed.
    6. If the returned State is different from the current one, StateMachine invokes current State's _leave() method.

### StateMachine
Manage the StateMachine life cycle. Can contain States/varibles/parameters/functions.

Members:

	- StateMachine(id)
	- add_state(state)
	- get_state(id)
	- set_initial_state(state)
