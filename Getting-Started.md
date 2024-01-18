## Requirements
- Git: https://git-scm.com/
- Go (at least v1.13): https://golang.org/doc/install

If you need advanced script support for text rendering (such as Arabic, Hebrew, Asian languages, ...) you will also need:
- HarfBuzz: https://harfbuzz.github.io/install-harfbuzz.html
- FriBidi: https://github.com/fribidi/fribidi

## Create project
Create a new project that will be using the canvas library:

```bash
mkdir project
cd project
export GO111MODULE=on
go mod init main
go get -u github.com/tdewolff/canvas
```

## Basic template
Create `main.go` with the following contents:

```go
package main

import (
	"[github.com/tdewolff/canvas](http://github.com/tdewolff/canvas)"
	"[github.com/tdewolff/canvas/renderers](http://github.com/tdewolff/canvas/renderers)"
)

func main() {
	// Create new canvas of dimension 100x100 mm
	c := canvas.New(100, 100)

	// Create a canvas context used to keep drawing state
	ctx := canvas.NewContext(c)

	// Create a triangle path from an SVG path and draw it to the canvas
	triangle, err := canvas.ParseSVGPath("L60 0L30 60z")
	if err != nil {
		panic(err)
	}
	ctx.SetFillColor(canvas.Mediumseagreen)
	ctx.DrawPath(0, 0, triangle)

	// Rasterize the canvas and write to a PNG file with 3.2 dots-per-mm (320x320 px)
	if err := renderers.Write("getting-started.png", c, canvas.DPMM(3.2)); err != nil {
		panic(err)
	}
}
```

## Run
We run the basic template which will output a file `getting-started.png`.

```bash
go run main.go
```

![Triangle](https://raw.githubusercontent.com/tdewolff/canvas/master/resources/docs/getting-started/getting-started.png)