### Props

* x
* y

### Creating Points

```coffeescript
# direct "new"
new Point 3, 4

# using 'point' builder function
point 3, 4

# from strings
point "3, 4"

# from object
point x: 3, y: 4

# from array
point [] 3, 4
```