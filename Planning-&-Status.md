Features that are planned to be implemented in the future, with important issues in bold. Also see the TODOs in the code.

### General

* Fix slowness in the rasterizer (text\_example.go is slow! use rasterized cache for each glyph/path)
* Use general span placement algorithm (like CSS flexbox) that replace the current Text placer, to allow for text, image, path elements (e.g. inline formulas, inline icons or emoticons, ...)
* ~~Use word breaking algorithm from [Knuth & Plass](http://defoe.sourceforge.net/folio/knuth-plass.html), implemented in JS in [typeset](http://www.bramstein.com/projects/typeset/). Use letter stretching and shrinking, shrinking by using ligatures, space shrinking and stretching (depending if space is between words or after comma or dot), and spacing or shrinking between glyphs. Use a point system of how ugly breaks are on a paragraph basis. Also see [Justify Just or Just Justify](https://quod.lib.umich.edu/j/jep/3336451.0013.105?view=text;rgn=main).~~
* Load in Markdown/HTML formatting and turn into text
* Add OpenGL target, needs tessellation (see Delaunay triangulation). See [Resolution independent NURBS curves rendering using programmable graphics pipeline](http://jogamp.com/doc/gpunurbs2011/p70-santina.pdf) and [poly2tri-go](https://github.com/ByteArena/poly2tri-go). Use rational quadratic Beziérs to represent quadratic Beziérs and elliptic arcs exactly, and reduce degree of cubic Beziérs. Using a fragment shader we can draw all curves exactly. Or use rational cubic Beziérs to represent them all exactly?

### Fonts & Text

* ~~**Compressing fonts and embedding only used characters**~~
* **Use ligature and OS/2 tables**
* ~~Support EOT font format~~
* Font embedding for EPS
* Support font hinting (for the rasterizer)?
* Join font decorations in text so that underline is continuous with e.g. superscript parts

### Paths

* **Avoid overlapping paths when offsetting in corners**
* Get position and derivative/normal at length L along the path
* Simplify polygons using the Ramer-Douglas-Peucker algorithm
* Intersection function between line, Bézier and ellipse and between themselves (for path merge, overlap/mask, clipping, etc.)
* Implement Bentley-Ottmann algorithm to find all line intersections (clipping)

### Far future

* Support fill gradients and patterns (hard)
* Load in PDF, SVG and EPS and turn to paths/text
* Generate TeX-like formulas in pure Go, use OpenType math font such as STIX or TeX Gyre

## Status
### Targets
| Feature | Image | SVG | PDF | EPS | WASM Canvas | OpenGL |
| ------- | ----- | --- | --- | --- | ----------------- | ------ |
| Draw path fill | yes | yes | yes | yes | yes | no |
| Draw path stroke | yes | yes | yes | no | yes | no |
| Draw path dash | yes | yes | yes | no | yes | no |
| Embed fonts | | yes | yes | no | no | no |
| Draw text | path | yes | yes | path | path | path |
| Draw image | yes | yes | yes | no | yes | no |
| EvenOdd fill rule | no | yes | yes | no | no | no |

* EPS does not support transparency
* PDF and EPS do not support line joins for last and first dash for closed dashed path
* OpenGL proper tessellation is missing

### Path
| Command | Flatten | Stroke | Length | SplitAt |
| ------- | ------- | ------ | ------ | ------- |
| LineTo  | yes     | yes    | yes    | yes     |
| QuadTo  | yes (CubeTo) | yes (CubeTo) | yes | yes (GL5 + Chebyshev10) |
| CubeTo  | yes     | yes    | yes (GL5) | yes (GL5 + Chebyshev10) |
| ArcTo   | yes | yes | yes (GL5) | yes (GL5 + Chebyshev10) |

* Ellipse => Cubic Bézier: used by rasterizer and PDF targets (see Maisonobe paper)

NB: GL5 means a Gauss-Legendre n=5, which is an numerical approximation as there is no analytical solution. Chebyshev is a converging way to approximate a function by an n=10 degree polynomial. It uses the bisection method as well to determine the polynomial points.