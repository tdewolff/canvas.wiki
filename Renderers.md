Each renderer must implement the following interface:

```go
Size() (float64, float64)
RenderPath(path *Path, style Style, m Matrix)
RenderText(text *Text, m Matrix)
RenderImage(img image.Image, m Matrix)
```

Currently the following renderers are implemented:

- Rasterizer (PNG, JPG, GIF, TIFF, ...): `"github.com/tdewolff/canvas/renderers/rasterizer".Rasterizer`
- PDF (portable document format): `"github.com/tdewolff/canvas/renderers/pdf".PDF`
- SVG (scalable vector graphics): `"github.com/tdewolff/canvas/renderers/svg".SVG`
- EPS (encapsulated PostScript): `"github.com/tdewolff/canvas/renderers/eps".EPS`
- TeX/PGF: `"github.com/tdewolff/canvas/renderers/tex".TeX`
- HTMLCanvas (WASM): `"github.com/tdewolff/canvas/renderers/htmlcanvas".HTMLCanvas`
- OpenGL (work in progress): `"github.com/tdewolff/canvas/renderers/opengl".OpenGL`

## Status
| Feature | Raster | SVG | PDF | EPS | HTMLCanvas | OpenGL |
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