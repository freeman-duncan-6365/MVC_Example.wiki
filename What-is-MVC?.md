Model–View–Controller is a design pattern used in User Interface development. It consists of three interconnected parts that each handle one aspect of the user interaction. These parts are separated in order to maintain modularity and for re-use in other code.

## The Model
The Model is responsible for managing the data that the user interacts with through the other components of the interface. The Model should contain absolutely no logic for user interaction - it serves only to acts a repository for information and interface-agnostic functions. The Model can come in many forms, but it is often a type of database.

## The View
The View is what the user actually interacts with in an MVC application. It contains logic for handling UI events and drawing elements to the screen accordingly. The View may be dependent on the general type of information the model contains, but should not directly interface to the model.

## The Controller
The controller is the glue between the Model and the View. The controller will update the model when information is received from the user, and will update the view when the model changes. Usually this operation is compound - the user will change a value on the model which causes other values to update and redraw the interface.

Next: [Your first Tkinter app](wiki/The-Model)
