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

If mouse click is not input, but action is an input, the select part should be an action? But select part is triggered by click on a button in ui, how come ti will be an action? Aren't actions in unreal limited in context to what you press?

Well actually actions in UE have a trigger state, and can represent start, ongoing and finish events, i.e. directly map to specific inputs just under different name!

How do we implement controller support in editor? If we just have cursor, and then panel to click on - that will just like mouse, but it is lame. Better will be some kind of popup menu to select stuff instead of moving your cursor to panel.

I.e. cursor state is kind of separate from edit state.

Can we wrap cursor state in UE input actions? Would be great.

I.e. for controller only we will have input action to open up selection wheel.

For mouse we will have click\hold\release actions, but their state will be processed by separate class that will server as input to edit state FSM?

Should be this mouse state be encapsulated inside edit state? That will mean that edit state is aware of mouse, should we avoid that? On plus side, that state is relevant to selection mode only?

So we have 3 options:
Mouse hold state is
 * separate from edit state
 * encapsulated in the edit state
 * represented by multiple edit states

Well only first one makes sense - because other wise it implies that you can mix inputs should handle that, which is not true.

Right angle to look at this is not form FSM point of view but from state - point of view. Edit state is clearly separate - you should not mix it is mouse state.

How should the interact then? FSMs are kind of black boxes. Well actually edit state should not affect mouse state at all, and mouse state should affect edit state via standart iterface. And that interface would not include enchanced input actions - they actually more for key binding\remmaping than anything else.

Why i can not return interface from within functions in that interface? TScriptInterface is the answer.

How do you handle input without an pawn? Well pawn is not necessary, you always have player and player input.

Edit state is part of game mode - so that is why interface functions are on game mode graph.

Player controller handles input - so that is where mouse state should be.

How do we change mouse state? 

EMouseCursor::Type

Looks like there is variable in player controller of this type: TEnumAsByte<EMouseCursor::Type> CurrentMouseCursor;

UGameViewportClient polls this variable: UGameViewportClient::GetCursor - dead end?

UMG stands for Unreal Motion Graphics - Unreals UI library. 

FUMGDragDropOp - apparently there is some kind of support for drag and drop?

	// If the viewport isn't active or the console is active we don't want to override the cursor
	if (!FSlateApplication::Get().IsActive())
	{
		return EMouseCursor::Default;
	}

What it FSlateApplication?
Slate is a completely custom and platform agnostic user interface framework
Than what the hell is UMG?
UMG supports blueprints and uses slate under hood. Slate is C++ only.

CurrentMouseCursor should work. But it does not. Exactly, after pressing on button I need another click on field to actually show cursor? Why?

* FSlateUser::UpdateCursor
  * FSlateUser::QueryCursor
    * SViewport::OnCursorQuery
      * FSceneViewport::OnCursorQuery
        * UGameViewportClient::GetCursor
  * FSlateUser::ProcessCursorReply
    * FWindowsCursor::SetType

Ok, mouse behaviour is more complicated.

There is mouse capture by player controller - basically to move camera instead of mouse, and player controller can hide mouse.

Then then there is mouse capture by game window itself, and lock (constraining mouse to game window).

To investigate: 
* Set viewport mouse capture mode

* Set ignore look input
AController::SetIgnoreLookInput(bool bNewLookInput);
Seems very dumb in its implementation. Prevents changing FRotator RotationInput; It does not care actually was it mouse or anything else.
I.e. player controller does not capture mouse. It hides it and uses it for its RotationInput.

How enchanced input causes RotationInput to change?
Well they use BP to pass IA_Look (bound to a mouse) into APawn:(Why?):AddControllerYawInput() -> PC->AddYawInput() -> IsIgnoreLookInput().

So now question is, how Enhanced Input caputres the mouse?





