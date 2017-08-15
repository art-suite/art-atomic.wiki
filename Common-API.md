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

Arithmetic is performed piecewise, one property pair at a time, and a new object is returned:

```coffeescript
p1 = point 1, 2
p2 = point 3, 4

p1.add p2
# > point(4, 6)

p2.sub p1
# > point(2, 2)
```

In addition to the pure-functional arithmetic methods, there are also mutation-based variants. These are useful to optimize performance by minimizing the number of objects created. They work the same as above except you also specify an object to place the result into instead of creating a new object. For safety, only mutate objects you can prove no other reference exists. Example:

```coffeescript
temp = new Point # guaranteed local point with no external referenes

# add p1 and p2, put the result in temp - also, temp is the return value
out = p1.add p2, temp
# > point(4, 6)
# out == temp

# add p1 and p2, put the result in temp - also, temp is the return value
out = p1.mul temp, temp
# > point(4, 12)
# out == temp; the old value of temp was clobbered
# It's always safe to use the "into" value as either input.
```

### Comparison: .lt, .gt, .gte, .lte, .eq, .neq, between

All atomics support a full set of comparators. Like the arithmetic operators, they are applied piecewise, one property pair at a time. They only return true if **all** pair-wise comparisons are true. The exception is `neq` see it's definitions below.

Pair-wise Operators:
* lt: <
* gt: >
* gte: >=
* lte: <=
* eq: == (JavaScript ===)

Derivative Operator:
* neq: `!(a.eq b)`

### Getters: .inspectedObjects, .plainObjects, .array

* .inspectedObjects returns a value suitable for human inspection
* .plainObjects is the same as .toObject()
* .array is the same as toArray()

### Interpolation: .interpolate

Interpolation provides a linear interpolation between two atomics of the same type using pairwise interpolation for each property. Interpolate takes two arguments: the second object, `b` and a number, `i`. When `i == 0`, `this` is returned. When `i == 1` then `b` is returned. For any other value, a linear interpolation a new object is returned with each property set to the pairwise interpolation of the source properties.

```coffeescript
a = point 1, 2
b = point 3, 4

a.interpolate b, .25
# > point(1.5, 2.5)
```

### Export: .toJson, .toString, .toArray, .toObject

* .toJson() -> json string
* .toString() -> string
* .toArray() -> array of the property values
* .toObject() -> plain object containing each property