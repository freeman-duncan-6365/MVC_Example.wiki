The very first element of the program we'll explore is The Model. If you read 'What is MVC' you should know that this structure will take care of backend operations for our app.

Here are the functional parts of `model.py`:
```python
class Model:
    def __init__(self):
        self.number_a = 0
        self.number_b = 0

    def get_sum(self):
        return self.number_a + self.number_b

    def get_diff(self):
        return self.number_a - self.number_b
return "%i %i" % (self.number_a, self.number_b)
```

The model is mostly self-explanatory, but it is important to note that there is no UI code in our model. We should not have to reference the tkinter module here, and we don't.

Next: [The View](wiki/The-View)
