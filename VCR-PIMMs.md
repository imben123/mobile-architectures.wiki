**View-Controller-Routing, Presenter-Interactor-Manager-Model**<br>
(our architecture design at flypay 😁)

![](VCR-PIMMs/7D00BF7D-4DF8-4708-937C-3638FCC69AA1.png)

You can see it strongly resembles VIPER.

The key differences are;
* Managers (often known as Services) are included whereas in VIPER they are considered external components and not part of the app architecture.
* Routing is considered part of the UI layer and not the presentation layer
* The routing is more strictly defined
* The assembly is not done by the Routing but by separate factory classes which allows for swapping components at compile time.

This architecture was designed to very strictly decouple the UI from the business logic as well as the routing. This allows any component of the UI to be swapped out at compile time in order to "white label" the business logic and allow it to fit into any UI.

#### Flows and Flow controllers
These handled the routing of the apps by implementing routing interfaces defined by the view controllers. Multiple flow's could be chained by implementing the flow's routing interfaces in a flow controller

#### View and Controller
Simple UI component<br>
It will listen to the presenter which would tell the View to display data.<br>
User interactions are passed to the presenter to handle<br>
Routing events (either directly from the UI or from the presenter) are delegated to the routing.

#### Presenter
Translates data to a view model to be displayed.<br>
Handles user actions and determines the action to be performed by the business logic.

#### Interactor
Acts as the primary interface to the business logic. Doesn't directly interact with components such as API's databases and models.

#### Managers
Hold's the state of the app and provides it as immutable models.<br>
When required will perform background tasks such as communicating with an API and database.<br>
Also performed parsing and caching of data.

- - - -

### Pros
✓ Business logic is highly testable<br>
✓ Routing is decoupled from UI and business logic<br>
✓ Business logic doesn't need to import UIKit (existed in a cross platform framework)

### Cons
✗ Lots of boiler plate (we wrote many Xcode/Android Studio templates)<br>
✗ No scoping for managers (our manager classes were effectively singletons without global access)<br>
✗ Routing was over-architected and painful to use

### My Opinion
We wouldn't want to use this as it's not designed for our purpose, but it's an example of how you can adapt common architectures such as VIPER to suite your own needs.

