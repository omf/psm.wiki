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

### State
![Structure](https://github.com/omf/psm/blob/master/images/state.png)

A State.

Members:
	- State(id, SateMachine): el constructor acepta dos parámetros. El Id por ser un Element y la máquina de estados a la que va a pertenecer. Los elementos de una máquina se crean en en una clase heredada de StateMachine, así que el segundo parámetro será típicamente "self". Durante la construcción del State, éste se autoañade a la máquina de estados.
	- run(stateMachine): se ejecuta en cada tick una vez hemos entrado en el estado y sigamos en él. Se encarga de evaluar cada transición y de ejecutar la tarea (task()) asignada al estado mientras la máquina de estados se encuentre en ese estado.
	- set_stay_transition(transition): asigna la transición encargada de decidir bajo qué condiciones permanecemos en el estado (bucle). Sólo existe una stay_transition.
	- add_state_transition(transition, toState): añade una transición a un estado.
	- __enter(stateMachine): privado. Se ejecuta al entrar en el estado. Invoca a onEnter si existe.
	- __leave(stateMachine): privado. se ejecuta al salir del estado. Invoca a onLeave si existe.
	- __task(stateMachine): privado. ejecutada por run() en cada ciclo antes de evaluar cada transición. Invoca a onTask si existe.
