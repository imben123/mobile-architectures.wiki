**Model-View-View Model**

The next and most modern instalment in the MV* architecture patterns

![](MVVM/1*uhPpTHYzTmHGrAZy8hiM7w.png)

This is very similar to MVP in that;
* MVVM treats the view and controller as the View
* There is no tight coupling between the View and the Model

The main difference is the direction of the flow of logic.<br>
In MVP the presenter will do business logic and then tell the view to display it, whereas in MVVM the view binds to the View Model, listening for events on which it will update it's display.

This allows first for some decoupling between the view and view model. The view can define an interface which would include observables to **bind** to, as well as observers to handle the user interaction. The View can receive the View Model as an injected dependancy decoupling them.

Now the View Model can invoke changes on the model and update itself with the latest state. The view will see these changes due to it's bindings and update accordingly.

On top of decoupling we can now think of the View Model as a UI framework independent representation of our View. This is great for unit testing as we can make assertions on the data it exposes without having to use a mock/spy to replace the view.

### MVVM with Reactive/ReactiveX
Due to MVVM's use of bindings to communicate between the View and View Model, it is very common to pair this architecture with a Reactive design. Reactive design makes use of the **Observer pattern**  to update components of a state change in the model.

In Swift and Kotlin Reactive design has been made much simpler due to first order functions, so the bindings can be easily implemented as closures which observers can set and _react_ on.

More commonly, however, is to use a ReactiveX framework. This pattern combines the observer pattern, with functional programming paradigms by describing all actions and state changes as streams of events which can be transformed and observed. You can see more here: [ReactiveX](http://reactivex.io)

**Note** ReactiveX is not required, but it does compliment this architecture well.

- - - -

### Pros
✓ More testable than MVP<br>
✓ Still easy to use although some understanding of bindings is required<br>
✓ Better separation of concerns <br>
✓ Bindings mean you write less code

### Cons
✗ Still suffers from a disorganised business logic component<br>
✗ Scope of the business logic still determined by the UI<br>
✗ Still no input on routing

### My opinion
This is the most clean of the MV* architectures and is very popular at the moment. It's got good separation of concerns and is easy to test.<br>
I'm a fan of it 😄

ReactiveX frameworks are **not** a requirement so don't let that put you off, however using them can help simplify the code.

It still doesn't address routing, and how to structure code within the View Model so careful planning is still needed here. I would recommend using a routing pattern called The Coordinator Pattern. Here is a great blog post on that: [An iOS Coordinator Pattern | Will Townsend](https://will.townsend.io/2016/an-ios-coordinator-pattern)