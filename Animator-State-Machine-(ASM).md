Overview
-----
The Animator component in Unity relies on its own internal finite state machine to determine how a model should be animated. It uses a heavily optimized state machine (Animator Controller) to control its inbuilt animation features. The `RoaringFangs.ASM` classes allow you to take advantage of its state machine and the extensive Unity Editor support for defining its structure and logic.

Some key features include
 - Ability to define state entry/exit _verify_ methods for asserting preconditions and graceful operation rollback
 - Queuing of state behavior execution
 - Coroutine queue for chaining dependent asynchronous operations (such as scene loading and feature detection)
 - Tags for finding behaviors on states at runtime
 - Runtime-accessible events for any (managed) state entry, update or exit

`StateController` and `ControlledStateManager`
-----
These two classes go hand-in-hand when defining the structure of our ASM.

`StateController` inherits from `UnityEngine.StateMachineBehavior` and is used on the animator controller state machine.
`ControlledStateManager` interacts with `StateController`s by managing them with its own logic.

 - `StateController` overrides `StateMachineBehavior`'s basic state (machine) methods such as `OnStateEnter/Exit()` and replaces them with deferred (queued) calls to _verify_ and _managed_ versions of these methods.
 - Once per `Update()` or by calling `Process()`, `ControlledStateManager` asserts that all of the the `StateController`s on a state the Animator is entering/exiting are valid by calling `StateController.OnManagedStateVerifyEnter/Exit()` on each one.
 - If any `StateController` _verify_ method throws an exception, none of the enqueued `StateController` operations for that state are called and the `ControlledStateManager` will return to its prior state without invoking the prior state's managed state methods.