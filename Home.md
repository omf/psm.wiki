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

  - `StateMachine(id)`
  - `add_state(state)`
  - `get_state(id)`
  - `set_initial_state(state)`

### State
![Structure](https://github.com/omf/psm/blob/master/images/state.png)

A State.

Members:

  - `State(id, sateMachine)`: takes an id and the parent StateMachine object
  - `run(stateMachine)`: invoked by stateMachine on every StateMachine step. Evaluates all the State's StateTransitions and runs the asigned task.
  - `set_stay_transition(stateTransition)`: assigns the loop StateTransition. That is, the transition that is evaluated after the rest of transitions are evaluated and none of them is going to be followed.
  - `add_state_transition(stateTransition, toState)`: adds a stateTransition and the state that should be followed if stateTransition evaluates to true.
  - `_enter(stateMachine)`: invoked when stateMachine enters this State
  - `_leave(stateMachine)`: invoked when stateMachine exits this State
  - `task(stateMachine)`: task to always run in every execution.


### StateTransition
![Structure](https://github.com/omf/psm/blob/master/images/transition.png)

A state transition.

Members:
  - `StateTransition(id)`
  - `log_once()`: tells the transition to only log once wether the condition/s evaluation is true.
  - `add_condition(condition)`: adds a TransitionCondition. Adding more than one condition implies an AND operation between them.
  - `follow(stateMachine)`: evals the assigned conditions and returning the next state.
 
### TransitionCondition [interface]
![Structure](https://github.com/omf/psm/blob/master/images/condition.png)

A transition condition. Must inherit from this class and override evaluate() and/or reset() methods. The same condition object can be reused in differente StateTransition objects.

Members:

  - `TransitionCondition(id)`
  - `evaluate(stateMachine)`: overriden to perform the needed operations. Must return True or False
  - `reset(stateMachine)`: overriden to perform any kind of setup or reset operation before `evaluate()` is executed.

As they receive a StateMachine as parameter any variable or function belonging to that StateMachine can be used by the TransitionCondition.

### LambdaCondition(TransitionCondition)

A oneliner condition.

Miembros:

  - `LambdaCondition(id, lambda)`: receives the lambda expression.

Typically:
  - `lambda SM: <expression over SM>`

ie:
  - `lambda SM: SM.i == 0`

### Notes
  - A State belongs to one and only one StateMachine
  - A StateTransition belongs to one and only one State
  - A TransitionCondition (if it doesn't preserve any state) can be shared between different States.
