```python
class Controller:
    def __init__(self, view, model):
        self.view = view
        self.model = model
        self.view.entry_a_listener = self.entry_a_modified
        self.view.entry_b_listener = self.entry_b_modified
        self.show_calculations()

    def entry_a_modified(self, content):
        if content.isdigit():
            self.model.number_a = int(content)
            self.show_calculations()

    def entry_b_modified(self, content):
        if content.isdigit():
            self.model.number_b = int(content)
            self.show_calculations()

    def show_calculations(self):
        self.view.set_sum(self.model.get_sum())
        self.view.set_diff(self.model.get_diff())
```
The controller consists of 3 things:
1. A reference to the view
2. A reference to the model
3. Methods, callbacks, and bindings that link one to the other

Perhaps the most important parts of this class are the following lines: 

```python
self.view.entry_a_listener = self.entry_a_modified
self.view.entry_b_listener = self.entry_b_modified
```

This is the piece of code that bind the view's listener callbacks to the controllers member functions. The full path of a user interactions is so:
1. The user changes a UI element, causing a `StringVar` to update its callback on the view.
2. The callback on the view fires entry\_\*\_listener callback, which has been linked the controllers methods.
3. The controllers methods parse the updated value, and pass it to the model.
4. The controller calls `show_calculations()` and the model is used to calculate the sums and differences between its values
5. The view is notified of these changes, and updates the `StringVar`s corresponding to the output boxes.

It's quite a path, but it makes sure that each component only has one job, and that each can be repurposed. This general format can be applied to an enumerable number of projects, and staying within its bounds make for safe, predictable software.
