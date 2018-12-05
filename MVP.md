**Model-View-Presenter**

Another entry in the MV* architectures! See this great blog post on distinguishing between them [iOS Architecture Patterns – Medium](https://medium.com/ios-os-x-development/ios-architecture-patterns-ecba4c38de52)

![](MVP/1*hKUCPEHg6TDz6gtOlnFYwQ.png)

MVP was the developer community's response to MVC, and historically is the main architectural pattern adopted in the Android community in the early days.

#### Model
Same as MVC - just the model objects.

#### View
Dumb(!) view. This is done by combining any aspect of UI including the view lifecycle and navigation into the view layer. No business logic allowed (except routing 🤔)

#### Presenter
Sit's between the view and model and handles the business logic, handling user interactions using components to do persistence and API communication, updating the model objects and telling the view to display updates.

- - - -

### Pros
✓ Solves the main problems caused by MVC<br>
✓ Very easy to use<br>
✓ Probably the pattern currently used on Android(?)<br>
✓ It's possible to test the presenter layer

### Cons
✗ Bad separation of concerns<br>
Due to the view instantiating the presenter, and doing it's own routing the view is still partially coupled to the business logic.<br>
✗ Scope of business logic defined by View classes<br>
✗ No rules around the structure of the business logic. Bad practice could cause this to be hard to test, even though we've isolated the view from it.

### My opinion
MPV is a step in the right direction but I still believe it to be too loose, not providing enough structure and guidance to make an easy to use and familiar codebase.<br>
If there was a lot more structural planning behind the Presenter layer, then it would be a very flexible and easy to adopt pattern.