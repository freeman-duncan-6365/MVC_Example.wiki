Before we begin to develop a full MVC application, we will first get a feel for the user interface library we're using. Tkinter is a cross-platform UI library for Python. It contains a few primitives such as buttons, text entries, and list boxes that we can use to compose an entire interactive program.

## Documentation
Before we go any further, I'd like to point out that this documentation is rather short and is meant to clear up the process of getting started. Therefore I would suggest that you use the following resources for actual development:
* [Python docs for Tkinter](https://docs.python.org/3/library/tkinter.html)
* [Effbot](https://effbot.org/tkinterbook/tkinter-index.htm)

## The basics
In order to begin using tkinter, all you need to do is import its module. Here we'll go ahead and import everything from the library, because I'm lazy. Next, we'll create what's called the root window. This object contains a description of the window that Tkinter knows how to draw on. The method 'mainloop' on the the root window will block until our application is closed, and will handle dispatch of events that are fired by the user. More on that later. Running this code should bring up an empty window. If it does not, there might be something wrong with your installation.

```python
from tkinter import *
root = Tk()
root.mainloop()
```

## A button and an event
The following program will create a window, add a button to it, and add a button that says 'Push me' and print 'Hewwo' when pushed.  
```python
from tkinter import *

def hello():
    print("Hewwo, world!")

root = Tk()
button = Button(root, text="Push me", command=hello)
button.pack()
root.mainloop()
```
The new information here lies in lines 7 and 8. 
`button = Button(root, ...)` Will create a new button widget on the root window and store a reference to it in 'button'. The arguments are as follows:
* `text="Push me"`: Set the button's text to "Push me"
* `command=hello`: Set the button's callback to the `hello` function

The callback represents an event fired by the button. When the button is pushed, the function that we supplied to it earlier will be called. That's really all an event is - a function pointer.

`button.pack()`: You may have noticed that unless you include this line, the button does not appear on the screen. Why? The button has not been told where to appear yet. `.pack()` is a method on all Tkinter widgets that allows you to organize your UI. In the trivial case, this button will simply be placed on the screen. There are other methods of organization, most notably `.grid()`. I'd recommend playing with each to get a feel for them.

Next: [What is MVC?](wiki/What-is-MVC\?)
