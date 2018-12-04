# VIPER

View-Interactor-Presenter-Entity-Routing

![](VIPER/1*0pN3BNTXfwKbf08lhwutag.png)

Based on Uncle Bob's design of a Clean Architecture [Meet VIPER](https://mutualmobile.com/resources/meet-viper-fast-agile-non-lethal-ios-architecture-framework)<br>
The Book - [Amazon](https://www.amazon.co.uk/Clean-Architecture-Craftsmans-Software-Structure/dp/0134494164)

VIPER is a much more tightly controlled than the MV* architectures. It provides guidance on the assembly of the different components, thinks more about dependancy injection and abstracts the routing logic from the View.

On top of this is splits the presentation layer out from the business logic (which now exists in the Interactor). This makes the business logic much easy to organise. It also makes the business logic very testable, and unlike MVVM it doesn't require that you use bindings to connect the view which keeps the view as simple as possible.

Finally, almost all components communicate through interfaces giving loose coupling between UI, Business Logic and Dependencies. The routing assembles all of the other components linking them through their interfaces.

#### View
Incorporates all UI (Views, Controllers, Activities, Fragments etc.)<br>
View is to be kept as small as possible and should be UI tested not Unit tested.<br>
View's are told to display data by the presenter, and delegate all user interactions back to the presenter.<br>
The view owns the presenter and listens to events on

#### Interactor
Contains all of the business logic (of course will make use of components to do persistence, API communication, et al.)<br>
Interactors should be small, compose-able and testable.<br>
Totally UI agnostic. 

#### Presenter
Contains view logic for preparing content for display and reacting to user inputs. Think of it as a translator between business logic and UI.

#### Entity
This is just the viper name for a model object.<br>
Entities are dumb and immutable.

#### Router
The owns the navigation stack, and builds View, Presenter and Interactors linking them up and presenting the view.
The router implements a routing interface defined by the presenters so that the presenters can handle user interaction and delegate routing events back to the router.

- - - -

### Pros
✓ Well thought through and SOLID (clear separation of concerns and dependancy inversion)<br>
✓ Defines the routing of the app<br>
✓ Defines the assembly of the components to keep them decoupled<br>
✓ Highly testable behind the view and routing

### Cons
✗ Structures the business logic around the UI (i.e. interactors only exist for a view)<br>
✗ Lots of boilerplate code required to setup all of the interfaces between components<br>
✗ Routing ends up with quite a lot of control

### My Opinion
Viper is a great architecture, and provides a very strong set of guidelines. This makes it really easy for a team of developers to immediately understand how to navigate one another's code. It's also highly testable, clean and modular.

It's also a much more complex architecture than the MV* architectures, with  a much higher barrier to entry and a lot of necessary boilerplate code in all of the interfaces between the components.