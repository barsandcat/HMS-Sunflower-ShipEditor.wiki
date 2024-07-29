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

* Set ignore look input
AController::SetIgnoreLookInput(bool bNewLookInput);
Seems very dumb in its implementation. Prevents changing FRotator RotationInput; It does not care actually was it mouse or anything else.
I.e. player controller does not capture mouse. It hides it and uses it for its RotationInput.

How enchanced input causes RotationInput to change?
Well they use BP to pass IA_Look (bound to a mouse) into APawn:(Why?):AddControllerYawInput() -> PC->AddYawInput() -> IsIgnoreLookInput().

So now question is, how Enhanced Input caputres the mouse?


* SetViewportMouseCaptureMode

Utilitarian function:

UGameplayStatics::SetViewportMouseCaptureMode(const UObject* WorldContextObject, const EMouseCaptureMode MouseCaptureMode)

This enums are placed near and are near in project settings!
UENUM()
enum class EMouseCaptureMode : uint8
{
	/** Do not capture the mouse at all */
	NoCapture,
	/** Capture the mouse permanently when the viewport is clicked, and consume the initial mouse down that caused the capture so it isn't processed by player input */
	CapturePermanently,
	/** Capture the mouse permanently when the viewport is clicked, and allow player input to process the mouse down that caused the capture */
	CapturePermanently_IncludingInitialMouseDown,
	/** Capture the mouse during a mouse down, releases on mouse up */
	CaptureDuringMouseDown,
	/** Capture only when the right mouse button is down, not any of the other mouse buttons */
	CaptureDuringRightMouseDown,
};

UENUM()
enum class EMouseLockMode : uint8
{
	/** Do not lock the mouse cursor to the viewport */
	DoNotLock,
	/** Only lock the mouse cursor to the viewport when the mouse is captured */
	LockOnCapture,
	/** Always lock the mouse cursor to the viewport */
	LockAlways,
	/** Lock the cursor if we're in fullscreen */
	LockInFullscreen,
};

World->GetGameViewport()->SetMouseCaptureMode(MouseCaptureMode)

So what it is actually a UGameViewportClient?

/**
 * A game viewport (FViewport) is a high-level abstract interface for the
 * platform specific rendering, audio, and input subsystems.
 * GameViewportClient is the engine's interface to a game viewport.
 * Exactly one GameViewportClient is created for each instance of the game.  The
 * only case (so far) where you might have a single instance of Engine, but
 * multiple instances of the game (and thus multiple GameViewportClients) is when
 * you have more than one PIE window running.
 *
 * Responsibilities:
 * propagating input events to the global interactions list
 *
 * @see UGameViewportClient
 */

From where to where it propagates "input events"?

From 

bool UGameViewportClient::InputKey(const FInputKeyEventArgs& InEventArgs)

to

Maybe some how to bool UEnhancedPlayerInput::InputKey(const FInputKeyParams& Params)??


FSceneViewport::OnKeyDown -> ViewportClient::InputKey

Well GameViewportClient creates and manages FSceneViewport - "A viewport for use with Slate SViewport widgets."


UEnhancedPlayerInput::InputKey - lets trace it

FWindowsApplication::ProcessDeferredMessage(const FDeferredWindowsMessage & DeferredMessage) 
FSlateApplication::OnMouseDown(const TSharedPtr<FGenericWindow,1> & PlatformWindow, const EMouseButtons::Type Button, const UE::Math::TVector2<double> CursorPos)
FSlateApplication::ProcessMouseButtonDownEvent(const TSharedPtr<FGenericWindow,1> & PlatformWindow, const FPointerEvent & MouseEvent)
FSlateApplication::RoutePointerDownEvent
SViewport::OnMouseButtonDown(const FGeometry & MyGeometry, const FPointerEvent & MouseEvent)
FSceneViewport::OnMouseButtonDown(const FGeometry & InGeometry, const FPointerEvent & InMouseEvent) 
UGameViewportClient::InputKey(const FInputKeyEventArgs & InEventArgs)
APlayerController::InputKey(const FInputKeyParams & Params)
UEnhancedPlayerInput::InputKey(const FInputKeyParams & Params)


Wtf is this

         // Input preprocessors get the first chance at the input
	if (InputPreProcessors.HandleMouseButtonDownEvent(*this, MouseEvent))
	{
		return true;
	}

Slate does this shit: RouteEvent 

	/**
	 * Route an event along a focus path (as opposed to PointerPath)
	 *
	 * Focus paths are used focus devices.(e.g. Keyboard or Game Pads)
	 * Focus paths change when the user navigates focus (e.g. Tab or
	 * Shift Tab, clicks on a focusable widget, or navigation with keyboard/game pad.)
	 */

In the end it just feed event to widget which is view port (kind of backward isn't it?)

FSceneViewport::OnMouseButtonDown - here is where capture mode is actually used!

So what actually "capture" buy view port means?

Is it it?


/**
 * A Reply is something that a Slate event returns to the system to notify it about certain aspect of how an event was handled.
 * For example, a widget may handle an OnMouseDown event by asking the system to give mouse capture to a specific Widget.
 * To do this, return FReply::CaptureMouse( NewMouseCapture ).
 */
class FReply

	/** An event should return a FReply::Handled().CaptureMouse( SomeWidget ) as a means of asking the system to forward all mouse events to SomeWidget */
	FReply& CaptureMouse( TSharedRef<SWidget> InMouseCaptor )

	/** An event should return FReply::Handled().SetUserFocus( SomeWidget ) as a means of asking the system to set users focus to the provided widget*/
	SLATECORE_API FReply& SetUserFocus(TSharedRef<SWidget> GiveMeFocus, EFocusCause ReasonFocusIsChanging = EFocusCause::SetDirectly, bool bInAllUsers = false);
	/**
	 * An event should return FReply::Handled().LockMouseToWidget( SomeWidget ) as a means of asking the system to 
	 * Lock the mouse so it cannot move out of the bounds of the widget.
	 */
	FReply& LockMouseToWidget( TSharedRef<SWidget> InWidget )

LOL. Those comments are useless!

FSlateApplication::ProcessReply handles it looks like! Who calls it? It is in this Route thing.

Ok, Focus, Capture are actually operations of SlateUser!
For capture SlateUser has this structure PointerCaptorPathsByIndex. WTF! Why it is this complex?

/** Returns the unique identifier of the pointer (e.g., finger index) */ Maybe because it actually works with VR input as well?

Seems like caputre is a extra state tracking what widgets currently interact with mouse? Well it has to do with all that Route shit.

https://www.exportgeometry.com/blog/input-routing-deep-dive

So Input:

OS -> Slate -> Viewport -> PlayerController -> EnchancedInput.

This still does not explains why we have different mouse cursor??

What about stand alone launch?

Well it is even worse, on top of existing problem with extra mouse click to show cursor, you have it in some shit resolution! And with off set!

Hmm, what if this cursor overrides are just there to be override them, not turn them of or on. More specifically they are used by slate widgets internally, and if you build your ingame ui on them (and you do) you may run into them. We had that on the start: set variable Cursor on the widget

	UE_DEPRECATED(5.1, "Direct access to Cursor is deprecated. Please use the getter or setter.")
	/** The cursor to show when the mouse is over the widget */
	UPROPERTY(EditAnywhere, BlueprintReadWrite, Getter, Setter, BlueprintSetter="SetCursor", Category="Behavior", AdvancedDisplay, meta = (editcondition = "bOverride_Cursor"))
	TEnumAsByte<EMouseCursor::Type> Cursor;

Or we just need to manipulate current cursor image only. Will this work? Well it does, but widgets have offset.



