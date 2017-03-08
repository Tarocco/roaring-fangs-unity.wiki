Overview
-----
The Animator component in Unity relies on its own internal finite state machine to determine how a model should be animated. It uses a heavily optimized state machine (Animator Controller) to control its inbuilt animation features. The classes in the `RoaringFangs.ASM` namespace allow you to take advantage of its state machine and the extensive Unity Editor support for defining its structure and logic.

Design Goals
 - Promote an intuitive approach using familiar Animator editor, assets and components
 - Find a robust, uncomplicated manner of meshing with Unity's way of doing things
 - Make it deterministic and reliable for managing critical portions of the game.
 - Fail gracefully and informatively with an appropriate level of fault tolerance

Some key features include
 - Ability to define state entry/exit _verify_ methods for asserting preconditions and graceful operation rollback
 - Queuing of state controller method execution
 - Coroutine queue for chaining dependent asynchronous operations (such as scene loading)
 - Tags for finding state controller behaviors on states at runtime
 - Runtime-accessible events for any (managed) state entry, update or exit

`StateController` and `ControlledStateManager`
-----
These two classes go hand-in-hand when defining the structure of our ASM.

`StateController` inherits from `UnityEngine.StateMachineBehavior` and is used on the animator controller state machine.
`ControlledStateManager` interacts with `StateController`s by managing them with its own logic.

 - `StateController` overrides `StateMachineBehavior`'s basic state (machine) methods such as `OnStateEnter/Exit()` and replaces them with deferred (queued) calls to _verify_ and _managed_ versions of these methods.
 - Once per `Update()` or by calling `Process()`, `ControlledStateManager` asserts that all of the the `StateController`s on a state the Animator is entering/exiting are valid by calling `StateController.OnManagedStateVerifyEnter/Exit()` on each one.
 - If any `StateController` _verify_ method throws an exception, none of the enqueued `StateController` operations for that state are called and the `ControlledStateManager` will return to its prior state without invoking the prior state's managed state methods.
 
All transition logic should be handled by Animator _parameters_ and not direct calls to `Animator.Play()`. Animator _trigger_ parameters and transitions are ideal for this.


`SceneState`
-----
A `SceneState` is a `StateController` that lets you load and unload scenes upon state entry and exit, as well as instantiate objects after all (asynchronous) scene load coroutine operations for the state in the `ControlledStateManager` queue have completed and the active scene for the state has been set. Two lists of scenes can be loaded or unloaded in parallel at a time. The second list will only be loaded as soon as all of the scenes in the first list have finished loading, and objects will be instantiated after all scenes have been loaded and setting the active scene.

`SceneStates` can be configured to only load or unload a scene when they are entered or exited so that a scene can be loaded for the duration of being in a sub-state machine. For example, a "Gameplay Add-in" scene might contain several prefabs necessary for tracking scores and game events and need to exist for the entire duration of a session through multiple level state transitions until finally returning to a main menu when it is unloaded. By having a load-only `SceneState` at the sub-state machine entrance and an unload-only `SceneState` at its exit, the scene is loaded for the entire _lifecycle_ of the sub-state machine.