# Fields

- sx (scale x)
- sy (scale y)
- shx (scale x by y)
- shy (scale y by x)
- tx (translate x)
- ty (translate y)

# const matrixes (treat as read-only!)
```coffee
Matrix.identityMatrix: identityMatrix = new Matrix
Matrix.matrix0: new Matrix 0, 0, 0, 0, 0, 0
```

# Class methods
```coffee
Matrix.isMatrix: isMatrix = (v) -> v?.constructor == Matrix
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
mul: (m, into) ->
div: (m, into) ->

getScale: -> return @getS()

inspectBoth:            (pointName) -> "(#{@inspectX pointName}, #{@inspectY pointName})"
inspectX:               (pointName, nullForZeroString) ->
inspectY:               (pointName, nullForZeroString) ->cross

transform:              (a, b) ->
transformBoundingRect:  (r, roundOut, into) ->
transformDifference:    (v1, v2) ->
transformVector:        (a, b)->
transformX:             (x, y) -> transform1D x, y, @sx, @shx, @tx
transformXY:            (x, y) ->
transformY:             (x, y) -> transform1D y, x, @sy, @shy, @ty
inverseTransform:       (a, b) ->

invert:               (into)->
invertAndMul:         (m, into)->

rotate:               (radians, into) ->
scale:                (a, into) ->
scaleXY:              (x, y, into) ->

simplify: ->
translate:            (amount, into) ->
translateXY:          (x, y, into) ->

# new matrix with part changed
withAngle:            (a) -> @rotate a - @angle
withLocation:         (a, b) ->
withLocationXY:       (x, y) ->
withScale:            (a, b) ->
```

# Instance Getters

```coffee
angle: ->
determinantReciprocal: ->
exactScale: -> @_exactScale ||= point @xsv.magnitude, @ysv.magnitude
exactScaler: -> @_exactScaler ||= (@getXsvMagnitude() + @getYsvMagnitude()) / 2
float32Array: -> @fillFloat32Array new Float32Array 9
hasSkew: -> !@getIsTranslateAndScaleOnly()
inv: -> @invert()
inverted: -> @invert()
isIdentity: ->
isIntegerTranslateOnly: ->
isTranslateAndPositiveScaleOnly: ->
isTranslateAndScaleOnly: ->
isTranslateOnly: ->
location: -> point @tx, @ty
locationX: -> @tx
locationY: -> @ty
rounded: -> @getWithRoundedTranslation()
s:   -> point @sx, @sy   # returns the current scale
scaleX: -> @sx
scaleY: -> @sy
sh:  -> point @shx, @shy
t:   -> point @tx, @ty   # returns the current location
translationIsIntegral: ->
withRoundedTranslation: ->
xsv: -> point @sx, @shx
xsvMagnitude: -> sqrt @sx * @sx + @shx * @shx
ysv: -> point @sy, @shy
ysvMagnitude: -> sqrt @sy * @sy + @shy * @shy
```

