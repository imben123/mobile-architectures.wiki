# MVC

Model-View-Controller

![](MVC/model_view_controller_2x.png)

This is a simple to use pattern that many iOS developers will already be familiar with. It's documented by Apple here: [Model-View-Controller](https://developer.apple.com/library/archive/documentation/General/Conceptual/DevPedia-CocoaCore/MVC.html)

* Most Simple, easy to pick up
* Used by Apple
* Enforced in Cocoa and Cocoa Touch Frameworks
* This is seen in the Fora app codebase

#### Model
Refers to the model objects<br>
Platform independent - doesn't extend any iOS/Android class

#### View
This refers to UIView subclasses in iOS<br>
This refers to Activities, Fragments and Views on Android

#### Controller
Refers to the business logic, data stores, and interaction with 3rd party code and APIs.<br>
In iOS this stems from the UIViewController in iOS<br>
On Android it should be an independent class that doesn't extend any Android class.

- - - -

### Pros
✓ Simple and easy<br>
✓ Enforced in iOS<br>
✓ Recommended and used by Apple

### Cons
✗ Not designed to fit in with Android<br>
✗ Tenancy to put too much login in the Controller class<br>
✗ Little guidance in how to avoid implementing a _Massive View Controller_ architecture<br>
✗ Scope of business logic defined by Controller classes

### My opinion
It's a loose architectural pattern that's hard to compare between Android and iOS and leaves too much flexibility allowing for messy structures in your code.

It also doesn't give any guidance on how to structure your "Controller", how to inject your dependancies, and due to it's reliance on the view lifecycle methods is hard to make testable.

I would avoid this architectural design unless it was in combination with a lot more structural planning.