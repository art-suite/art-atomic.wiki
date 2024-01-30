[[Common API]]

# const matrixes (treat as read-only!)
```coffee
Matrix.identityMatrix
Matrix.matrix0 # all 0s
```

# Class methods
```coffee
Matrix.isMatrix: isMatrix = (v) ->
Matrix.matrix: matrix = (a, b, c, d, e, f) ->

Matrix.multitouch: (a1, a2, b1, b2) ->
Matrix.multitouchParts: (a1, a2, b1, b2) ->

Matrix.rotate: (radians) ->
Matrix.scale: (a, b) ->
Matrix.scaleXY: (sx, sy) ->

Matrix.translate: (a, b) ->
Matrix.translateXY: (x, y) ->
```

# Instance methods
```coffee
# m is scaler or matrix; into is optional
m.mul: (m, into) ->
m.div: (m, into) ->

m.getScale: -> return @getS()

m.inspectBoth:            (pointName) -> 
m.inspectX:               (pointName, nullForZeroString) ->
m.inspectY:               (pointName, nullForZeroString) ->

m.transform:              (a, b) ->
m.transformBoundingRect:  (r, roundOut, into) ->
m.transformDifference:    (v1, v2) ->
m.transformVector:        (a, b)->
m.transformX:             (x, y) -> 
m.transformXY:            (x, y) ->
m.transformY:             (x, y) -> 
m.inverseTransform:       (a, b) ->

m.invert:               (into)->
m.invertAndMul:         (m, into)->

m.rotate:               (radians, into) ->
m.scale:                (a, into) ->
m.scaleXY:              (x, y, into) ->

m.simplify: ->
m.translate:            (amount, into) ->
m.translateXY:          (x, y, into) ->

# new matrix with part changed
m.withAngle:            (a) -> 
m.withLocation:         (a, b) ->
m.withLocationXY:       (x, y) ->
m.withScale:            (a, b) ->
```

# Instance Getters

```coffee
m.angle
m.determinantReciprocal
m.exactScale
m.exactScaler
m.float32Array
m.hasSkew
m.inv
m.inverted
m.isIdentity
m.isIntegerTranslateOnly
m.isTranslateAndPositiveScaleOnly
m.isTranslateAndScaleOnly
m.isTranslateOnly
m.location
m.locationX
m.locationY
m.rounded
m.s
m.scaleX
m.scaleY
m.sh
m.t
m.translationIsIntegral
m.withRoundedTranslation
m.xsv
m.xsvMagnitude
m.ysv
m.ysvMagnitude
```