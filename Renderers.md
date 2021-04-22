Each renderer must implement the following interface:

```go
Size() (float64, float64)
RenderPath(path *Path, style Style, m Matrix)
RenderText(text *Text, m Matrix)
RenderImage(img image.Image, m Matrix)
```

Currently the following renderers are implemented:

- Rasterizer (PNG, JPG, GIF, TIFF, ...)
- PDF (portable document format)
- SVG (scalable vector graphics)
- EPS (encapsulated PostScript)
- TeX/PGF
- HTMLCanvas (WASM)
- OpenGL (work in progress)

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