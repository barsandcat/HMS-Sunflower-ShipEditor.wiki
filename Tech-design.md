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

In unreal Slate is old UI C++ platform, we have FSlateApplication, because slate is the root of application, even worse - in case of editor it is basically same application - and your game is just a widget.

UMG is for ingame ui, but still uses slate under the hood.

Player controller does not capture mouse at all, it just uses it as input for its RotationInput.

* Set ignore look input
AController::SetIgnoreLookInput(bool bNewLookInput);
Seems very dumb in its implementation. Prevents changing FRotator RotationInput; It does not care actually was it mouse or anything else.
I.e. player controller does not capture mouse. It hides it and uses it for its RotationInput.


This enums are placed near and are near in project settings! They are slate vidget that is veiwport settings. Yea, widget is actually a root.

enum class EMouseCaptureMode : uint8
enum class EMouseLockMode : uint8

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

Ok, Focus, Capture are actually operations of SlateUser!

Seems like caputre is a extra state tracking what widgets currently interact with mouse? Well it has to do with all that Route shit.

https://www.exportgeometry.com/blog/input-routing-deep-dive

So Input:

OS -> Slate -> Viewport -> PlayerController -> EnchancedInput.

Hmm, what if this cursor overrides are just there to be override them, not turn them of or on. More specifically they are used by slate widgets internally, and if you build your in game ui on them (and you do) you may run into them.

Indeed we just need to manipulate current cursor image only.

Bind mouse to edit state. State has to change cursor. Who has to store cursor widgets? HUD? Can you extend HUD class? Is it there? Or can you access it?

Yep game mode has a field for hud class. Make sens, but what does not - its just like game mode a logic class, nothing to do with UMG.

Who actually normally controls UI widgets? Viewport, because we add stuff to it?

What about "windows" showing and hiding, spawning? Looks like same shit - create widget add it to Viewport - and be done with it.

How work with UMG layouts https://www.youtube.com/watch?v=kTg2Le6QwrQ


Ok, what that shit with child \ parent widgets? Well slate does that shit, so it must be reflection. But what it is useful for in game?

When you create widget you need to pass in owning player. Why? What for? Does player can list all its widgets?
static_assert(TIsDerivedFrom<TPointedToType<OwnerType>, UWidget>::IsDerived
		|| TIsDerivedFrom<TPointedToType<OwnerType>, UWidgetTree>::IsDerived
		|| TIsDerivedFrom<TPointedToType<OwnerType>, APlayerController>::IsDerived
		|| TIsDerivedFrom<TPointedToType<OwnerType>, UGameInstance>::IsDerived
		|| TIsDerivedFrom<TPointedToType<OwnerType>, UWorld>::IsDerived, "The given OwningObject is not of a supported type for use with CreateWidget.");

Well it does not have to be player. Do objects have buitin storage for widgets??? Well UObject has outer interface - sort of like parent link?

https://joyrok.com/UMG-Layouts-Tips-and-Tricks

If Common UI supports controllers - then its must have plugin.

How does common UI changes general approach to UI?

Well, Common UI actually duplicates functionality of enhanced input to some extent. But there is experimental support for their combination.

Common UI elements have concept of being active - i.e. reviving input. So just like salte widget common ui widgets form a tree, and route input to higher z order elements, plus input is filtered only to active widgets - combination of both concepts makes implementing sane ui behavior easy.

Common UI injects itself into input chain very high up - at CommonGameViewportClient - before enchanced input.
Well there is a way since 5.2 to marry them together.
Despite Common UI being higher that enchanced input, they do allow you to create IMC that is then used by common UI. Its fucking cumbersome, but may be usable enough (after all there is limited ammount of actions you need in game, so pain will be limited).

Well, yea I do need prototype with common ui and enhanced input working together. I can push it into current editor project, but it does not have any normal game in it, so how valid will it be as prototype?
Its irrelevant - there is no point in doing editor without common ui, and enhanced input for the game itself is rather clear how to do.

Step 1 just follow Common UI quick start guide.

What exactly this guide is doing?

1. Viewport Input Routing Setup: Set your Game Viewport Client Class to CommonGameViewportClient. That is needed to intercept input.
2. Creating an Input Action Data Table: This contains definitions of actions and their binding to buttons.
3. Default Navigation Action Setup: Declares back and click actions... Clearly is an injection\connecting to some thing. To what exactly? What is "cardinal" input system  in Unreal Engine?

"The designated Click button substitutes for mouse clicks when highlighting buttons or other interactable elements, and the designated Back button is universally used for navigating backward from your current menu to a previous one."
Does not make much sense!

4. Controller Data Binding (Platform-Specific UI Elements)
This is UI input representation settings. What to draw to inform user what he has to press in order to do specific stuff.
It is per platform, per input type (input type is mouse+keyboard, game pad type, touch)

Project settings, common input settings refers to this asset.

5. Common UI Widget Library and Widget Styling

UMG has styles, but common UI uses its own style assets - for its own widgets.
Common UI styles can be assigned directly to widgets. 

You can set "teplated" style in project settings, that will act as default style, if it is not set in widget.

6. Default Throbber - an cursor to show during loading?
7. Default image resource asset - "NO TEXTURE" for assets absent or loaded?

More info about common ui\slate input routing
https://dev.epicgames.com/documentation/en-us/unreal-engine/input-fundamentals-for-commonui-in-unreal-engine

Ho ho.

Cardinal navigation is a must have.

Its generic system that implements behaviours like you pressing down in a list, and focus jumping to the top of the list, because that was last element.
Or obvious forward and back - actions. 

MVP Common UI

1. Input interception - done
2. Action definitions - there is ready to use table
3. Setup cardinal navigation - how do you test it?
4. Setup keyboard and mouse as input for windows os - where do I get mouse and keys images? Lol: https://thoseawesomeguys.com/prompts/ there all of them
5. Redo current widgets using common ui widgets
6. Find styles for common ui


Well, there is common text, but no common button.

This may help:

I might not be correct but this is how I think it works. In your image I see your widget is named HUD_Field. If you want this to be the HUD where you display elements like buttons or text, this should be a CommonActivatableWidget with a Canvas onto which you place UI elements.

To create a Common Button, you need a BP that inherits from CommonButtonBase. Inside that BP all you need to add is a regular Button and Text to it if desired. You can find that in the Palette by twirling down "Common" or just searching for the elements in the search bar.

Back in your HUD Widget, you should see your newly created Common Button under "Common" in the Palette window. Add it like a regular button to your HUD's Canvas.

Looks like I will have to create style for ui my self.
https://medium.com/mighty-bear-games/how-to-find-a-ui-theme-for-your-game-3dc7ce3599fb

Yea designing ui is actually kind of hard. I probably need to find good sample to borrow from.
https://blog.tubikstudio.com/ui-design-basic-types-of-buttons-in-user-interfaces/

We should take miro as an example of and editor ui.

Still MVP needs to be done first.

How to build button in common ui properly? Omg Lyra uses common ui!
How to use common ui! https://www.youtube.com/watch?v=1wvHRJANOto

For button and style I probably have to create my own c++ button class. (Or just copy lyras).

Anatomy of lyra button:

W_LyraButton
  Handles style
  Handles\tweaks aligment
  Stores progress for hold  
ULyraButtonBase
  Adds text
ULyraButtonBase << common ui we can use this

And that is probably the simplest one. There is menu button, tab button - they handle animations and sounds, and support styles and hold progress.

Styles and input support are what I am interested in.

Another useful tool - Debug - Widget reflector.

CommonActionBoundButton - special button that is used by the common action bar is suspect. Do I need action bar? Sort of - but hovering near cursor.

Lyra uses one layout for entire game. This layout is basically z order of stuff:
* Game layer stack
* Game menu stack
* Menu layer stack
* Popup stack
Stack - activate able widgets stack

That actually all in common game plugin.

Still it does not help with mvp.

What is actually UI. Where is the border between game and ui?

Lyra plugins of interest:
Common Conversation

This 3 have package on them and edit? Why? 
UIExtension
CommonGame
CommonLoadingScreen
CommonUser
GameSettings
Game Subtitles

Pocket Worlds

They are shipped with lyra only. But, I can import them in my project:
https://dev.epicgames.com/documentation/fr-fr/unreal-engine/common-user-plugin-in-unreal-engine-for-lyra-sample-game
Just copy and enable

https://x157.github.io/UE5/LyraStarterGame/Plugins/

Question is half the answer.

So, this edit state I have, does belongs to view or to the model? To the game or the ui?

So pure ui vs pure game is simple. Game does not know about ui, ui does not know about the game, initialization just binds events together. Perfect.

But what if we have some thing more complicated involving user input and ui - like drag and drop. Drag and drop sure knows about ui.
Still does not know a shit about game actually.

Well if our edit state is a ui - then it should live in the screen. Which ok, i suppose.

Then we need actual blue print code that is not a ui. What its functions should be?

* Saving and loading.
* Structural post processing.
* Undo
* Rendering the ship
* Calculating stats

That shit can not live in the screen, so we need some kind of system for it.
Here is the shit that bothers me.
Do we need an istance of editor system in game?
Yea.
All the time?
No.
It needs special level.
Yea.
Almost like game mode. Or maybe a lyras "experience"?
https://x157.github.io/UE5/LyraStarterGame/Experience/

Yea... Kind of. Can we do away with game mode?

Yea, game mode can be associated with level.

Nice, now game part can be totaly in c++ - with no hints of blueprint support.

Some intermediate layer that uses it and exposes to blue prints, that are used by widgets.

Game mode manages our ship editor - class that wraps ship editor format. You can add modules to it at discrete coordiantes, it can undo\redo, you can delete modules etc.

Game mode creates ui for ship editor as well and binds them together. Editor ui widget stores current edit state. Game mode can actually be a middle man in all of communication between ui and editor. Its not even and editor per se it a ... Fuck blueprint is a bad name. ShipPlan. Here is the object we need.
Then save load of ship plan is actually up to game mode.

How does this ui widget interacts with lyras like stack?

Well it should be below it.

Who then manages and creates lyras like stack?

How it is done in lyra?

  



