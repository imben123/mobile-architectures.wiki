# RIBs

Router-Interactor-Builder

![](RIBs/ribs.png)

Uber's design based on VIPER but designed to incorporate better dependancy injection principals and an architecture that scales to a team of 500 mobile developers! [uber/RIBs GitHub Wiki](https://github.com/uber/RIBs/wiki)

The architecture thinks of an app as a tree of app-states where each node is defined by a RIB. Child RIBs are created by their parent and each branch defines a scope for business logic memory management.

![](RIBs/project-structure%20copy.png)

The acronym purposefully leaves out a "V" (view) and a "P" (presenter), as not every RIB needs to contain a UI part. It tries to separate the architecture from the View hierarchy.

Uber provide a RIBs framework for both Android and iOS which help to reduce boilerplate code (by hiding it in superclasses) and provide some runtime checks for memory leaks. They are optional.

#### Router
Uses builders to create child RIBs, and presents the view controller associated with the RIB if needed.<br>
The router also owns the interactor and the view controller for .

#### View(Controller)
Is dumb and should be UI tested not Unit tested<br>
The view presents data given to it by the presenter.<br>
The view reports user interactions to it's listener (the presenter).

#### Presenter (optional)
This is trivial is just implemented in the view controller.<br>
It adapts the model data from interactors into presentable data, e.g. Strings and colours.<br>
It also converts user interaction into actions which are passed back to the Interactor.

#### Interactor
Does all the business logic.<br>
Handles actions from the presenter.<br>
Actions that require routing are delegated to the router via a routing Interface.<br>
Reports updates in the model back to the presenter.

#### Builder
Responsible for instantiating concrete implementations of the Interactor, Presenter and View(Controller) and linking them up.

#### Component
Provides dependancies from parent RIBs to their children. This allows each RIB to have access to data passed in at a higher level in the tree, without having to pass it down as a pass-through dependancy at every layer. By existing inline with the RIBs, the dependancy graph is properly scoped ensuring that all inputs are definitely resolved when the RIB is instantiated.

- - - -

### Pros
✓ Very Structured<br>
✓ Includes routing<br>
✓ Clear definition of structure of dependancy injection<br>
✓ Very SOLID (open-closed, single responsibility, dependancy inversion)<br>
✓ Planned to be testable<br>
✓ Cross-platform support and documentation (iOS & Android)

### Cons
✗ Has strong opinions on how state should be communicated (e.g. it recommends using reactive event streams for communicating between RIBs)<br>
✗ Lots of boiler plate (it comes with Xcode/Android Studio templates)

### My Opinion
It's a very well thought through architecture and framework with a resemblance to VIPER. It's more strict in the implementation details and pushes you to use a particular style.<br>
It takes some getting used to so it is a big commitment to adopt.