Individual font files are represented by `Font`. Each font should go into a `FontFamily`, which can contain different fonts for different weights or for italic. From a `FontFamily` we can construct a `FontFace` at a given font size and weight/italic. This font face is what is used to create text objects.

Text objects can be generated as a simple text line, a text box, or using the more complex rich text environment allowing multiple font faces to be used.

## Fonts
Typical usage for font loading would look like the following:

```go
fontDejaVu := canvas.NewFontFamily("dejavu")
if err := fontDejaVu.LoadFontFile("DejaVuSans.ttf", canvas.FontRegular); err != nil {
    panic(err)
}
if err := fontDejaVu.LoadFontFile("DejaVuSans-Bold.ttf", canvas.FontBold); err != nil {
    panic(err)
}

face := fontDejaVu.Face(12.0, canvas.Black, canvas.FontBold, canvas.FontNormal)
```

Here we load two fonts into one font family. Next we select a font face at point size 12 from the font family. In this case the bold font is provided and will thus be used directly. If there is no bold font provided, the font face will use the regular font and use an artificial faux bold style.

## Text
We can draw a simple text line to a context for a given font face using `NewTextLine`:

```go
ctx.DrawText(10, 10, canvas.NewTextLine(face, "Lorem ipsum", canvas.Left))
```

This will draw the text "Lorem ipsum", with its baseline aligned to coordinates (10,10). The text anchor is on the left. To center the text horizontally around (10,10) you can use `canvas.Center`, or
to write the text to the left on (10,10) you can use `canvas.Right`.

We can draw a text box to a context for a given font face, a text string, the width and height of the box, the horizontal and vertical alignment of the text, the indentation of the first line, and the line stretch factor by using `NewTextBox`:

```go
ctx.DrawText(10, 10, canvas.NewTextBox(face, "Lorem ipsum", 100, 80, canvas.Left, canvas.Top, 0.0, 0.0))
```

If the horizontal alignment is set to `canvas.Justify`, the text is justified using Donald Knuth's line breaking algorithm. The various combinations of those settings can be observed in the following image.

![Text](https://raw.githubusercontent.com/tdewolff/canvas/master/resources/docs/text/text.png)

## Rich Text
A rich text environment allows for various font faces to be used in one text box. An example usage drawing two text spans with different font faces at coordinates (10,10) into a text box of size (100,80) follows:

```go
// Create a new rich text object with a default font face and write one text span
rt := canvas.NewRichText(face1)
rt.WriteString("Lorem ")

// Write a second text span with a different font face
rt.SetFace(face2)
rt.WriteString("ipsum")

// Convert to a text object and render
ctx.DrawText(10, 10, rt.ToText(100, 80, canvas.Left, canvas.Right, 0.0, 0.0))
```