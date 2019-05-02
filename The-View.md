We'll begin with a simplified view of the View (`view.py`):
```python
class View:
    def __init__(self, root_window):
        self.entry_a = Entry(root_window)
        self.entry_b = Entry(root_window)
        self.entry_sum = Entry(root_window)
        self.entry_diff = Entry(root_window)
        self.layout()

    def layout(self):
        self.entry_a.grid(row=0, column=0, sticky="nw")
        ...
```
These components of the View are relatively simple - all they do is create and align the widgets to a grid. I'd recommend browsing the tkinter documentation for the arguments passed to `.grid()` here, that fuction is quite handy. But this is probably not the part of the class that is difficult to understand at first, this is:

```python
    def __init__(self, root_window):
        self.textvariable_a = StringVar()
        self.textvariable_a.trace("w", self.entry_a_modified_callback)
        self.entry_a = Entry(root_window, textvariable=self.textvariable_a)

        self.entry_a_listener = lambda *args: None

    def entry_a_modified_callback(self, *args):
        self.entry_a_listener(self.textvariable_a.get())
```
Now at first these sections look quite nasty; there's lots of interconnection between these. Let's go through it line by line:

```python
self.textvariable_a = StringVar()
```
Here we're declaring a Tkinter variable. In order to get a callback when the Entry has new information, we need to register one and add it to our class.

```python
self.textvariable_a.trace("w", self.entry_a_modified_callback)
...
def entry_a_modified_callback(self, *args):
```
And now we register the callback with the variable we created. Now when we update that variable, it calls our member function.

```python
self.entry_a = Entry(root_window, textvariable=self.textvariable_a)
```
Creating an `Entry` with the textvariable argument associates it with that text variable - when we make a change to the entry widget, it is sync'd to our `StringVar`, and that will call our member function. So what's actually being called?

```python
def __init__(self, root_window):
    self.entry_a_listener = lambda *args: None

def entry_a_modified_callback(self, *args):
    self.entry_a_listener(self.textvariable_a.get())
```
You'll note that we only ever declare `self.entry_a_listener` in `__init__()` - and what the \*\*\*\* is `lambda *args: None`?

Well, it's a lot easier than you'd think. The lambda is really just a short, fancy way of saying this:
```python
def entry_a_listener(*args):
    # Nothing
```

So why are we putting it there? It'll be assigned by the controller in the [next section!](The-Controller)
