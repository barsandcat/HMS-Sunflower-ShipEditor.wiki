Since mouse has to have several states: selection mode, area selection mode, paint mode, pan mode, drag and drop mode - this looks like FSM.

We can use UINTERFACE for that base state class.

We can store current state as variable in blueprint, pass events in blueprint to  current state, and have a return value of new state.

Well we need to separate mouse press mouse hold and mouse release as inputs. In case of selection mode, when we click on placed element we should not select it immideatly, instead we need to wait for - if user holds, than we grab it. If user moves mouse that we box select stuff... I.e. we actually select stuff on mouse release. That means that parts can be highlighted but not yet selected selected.

What that means, is that we need to store if we had mouse pressed - to store intital coordinates for box selection and e.t.c.

Should we have a separate state instead? Selection - mouse clicked? Selection mouse clicked over part? What about case when user pans using keyboard while holding mouse?

If go down full - then we need states: mouse selection -> mouse selection hold -> mouse grab | mouse selection

What should be state object, and what can be just a variable in that state? In prefect world state is constant.

What is the state name we are talking about? User input context? Input state? Editor input state? Editor state? Edit state? State vs mode? State.

Wait, we need to accommodate controller support, use enhanced input - i.e. in edit state input should not  be "mouse click" but some form of input action!

May be some state can be left out - like hold? Or more specifically it should NOT, because just like "mouse" - "hold" is too specific!

How would drag and drop would work with controller?

Ha! Here it is - we need to focus on objective - it is not about drag and drop, it tweaking placed element position - instead of going full cycle - delete, select, paint, escape - we shorten it to drag and drop.

Should we have and undo?? Does KSP has undo? Yeaaa it does. Start of drag  is recorded as state you can return to, which is kind of lame. And there is redo.

Well, we can have wrap each change to the ship design as an command object that can both be applied and undone. Like really simple - add object, remove object, and crucially - move object, so you can undo your drag and drop in one go, unlike the KSP )

So, undo and command patter are separate from edit state. But edit state finally creates those commands. 

If mouse click is not input, but action is an input, the select part should be an action? But select part is triggered by click on a button in ui, how come ti will be an action? Arent actions in unreal limited in context to what you press?

Well actually actions in UE have a trigger state, and can represent start, ongoing and finish events, i.e. directly map to specific inputs just under different name!



