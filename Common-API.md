All ArtAtomic classes share a common, base API:

### Constructor: from string, array, object or constructor-params

All ArtAtomic classes support a standard set of ways you can build them. They are based on the name and order of each atomic's core properties. For example, Point's core props are defined as: `["x", "y"]`. Give that, you can construct points in all the following ways:

```coffeescript
new Point 1, 2
new Point [1, 2]
new Point x: 1, y: 2
new Point "1, 2"   
# The from-string constructor searches for the first two numbers in 
# a string, so nearly any string format works.

new Point 10
# == new Point 10, 10
# Each atomic has some additional, legal constructor parameters.
# In this example, point takes 1 number and sets both x and y to that number.
```

### Arithmetic: .add, .sub, .mul, .div

### Comparison: .lt, .gt, .gte, .lte, .eq, .neq, between

### Getters: .inspectedObjects, .plainObjects, .array

### Interpolation: .interpolate

### Export: .toJson, toString, .toArray, .toObject
