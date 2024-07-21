Since mouse has to have several states: selection mode, area selection mode, paint mode, pan mode, drag and drop mode - this looks like FSM.

We can use UINTERFACE for that base state class.

We can store current state as variable in blueprint, pass events in blueprint to  current state, and have a return value of new state.