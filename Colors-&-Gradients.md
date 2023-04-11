Colors use the `color.RGBA` type internally, and can be set as filling and stroking paint:

```go
SetFillColor(col color.Color)
SetStrokeColor(col color.Color)
```

or as `color.Color` to the following convenience functions which accept any type of paint (colors, gradients, patterns, and `canvas.Paint` directly):

```go
SetFill(ipaint interface{})
SetStroke(ipaint interface{})
```

You can create colors using `RGBA` or `Hex`:

```go
red := canvas.RGBA(255,0,0,0.0)
blue := canvas.Hex("#00ff00")
```

## Gradients
```go
SetFillGradient(gradient Gradient)
SetStrokeGradient(gradient Gradient)
```

The linear and radial gradients are supported. Both define a color gradient between `t ∈ [0,1]` with various color stops at positions in the interval. Linear gradients define a gradient between a start and end point, while radial gradients define a gradient between two circles (defined by a center point and a radius) with one circle inside the other (but not necessarily concentric).

```go
lin := canvas.NewLinearGradient(canvas.Point{0.0, 0.0}, canvas.Point{10.0,0.0})
lin.Add(0.0, canvas.Hex("#ff0000"))
lin.Add(0.5, canvas.Hex("#00ff00"))
lin.Add(1.0, canvas.Hex("#0000ff"))
ctx.SetFillGradient(lin)

rad := canvas.NewRadialGradient(Point{5.0,5.0}, 0.0, Point{10.0,5.0}, 10.0)
rad.Add(0.0, canvas.Red)
rad.Add(1.0, canvas.Blue)
ctx.SetStrokeGradient(rad)
```

## Color spaces and gamma correction

## Predefined colors

![Colors](https://github.com/tdewolff/canvas/raw/master/resources/docs/colors/colors.png)

[Source code](https://github.com/tdewolff/canvas/blob/master/resources/docs/colors/main.go)