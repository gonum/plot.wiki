`Plot.Save()` makes it easy to save a plot to a file. However, often one wants to plot directly to an `image.Image` or an `io.Writer`. This is possible. The trick is to create your own `draw.Canvas`. The following examples illustrate.

## Drawing to an image.Image
```go
package main

import (
	"image"
	"image/png"
	"os"

	"github.com/gonum/plot"
	"github.com/gonum/plot/plotter"
	"github.com/gonum/plot/vg/draw"
	"github.com/gonum/plot/vg/vgimg"
)

const dpi = 96

func main() {
	p, err := plot.New()
	if err != nil {
		panic(err)
	}
	l, err := plotter.NewLine(plotter.XYs{{0, 0}, {1, 1}, {2, 2}})
	if err != nil {
		panic(err)
	}
	p.Add(l)

	// Draw the plot to an in-memory image.
	img := image.NewRGBA(image.Rect(0, 0, 3*dpi, 3*dpi))
	c := vgimg.NewWith(vgimg.UseImage(img))
	p.Draw(draw.New(c))

	// Same the image.
	f, err := os.Create("test.png")
	if err != nil {
		panic(err)
	}
	if err := png.Encode(f, img); err != nil {
		panic(err)
	}
	if err := f.Close(); err != nil {
		panic(err)
	}
}
```

## Writing a plot to an io.Writer
```go
package main

import (
	"os"

	"github.com/gonum/plot"
	"github.com/gonum/plot/plotter"
	"github.com/gonum/plot/vg"
	"github.com/gonum/plot/vg/draw"
	"github.com/gonum/plot/vg/vgsvg"
)

const dpi = 96

func main() {
	p, err := plot.New()
	if err != nil {
		panic(err)
	}
	l, err := plotter.NewLine(plotter.XYs{{0, 0}, {1, 1}, {2, 2}})
	if err != nil {
		panic(err)
	}
	p.Add(l)

	// Create a Canvas for writing SVG images.
	c := vgsvg.New(3*vg.Inch, 3*vg.Inch)

	// Draw to the Canvas.
	p.Draw(draw.New(c))

	// Write the Canvas to a io.Writer (in this case, os.Stdout).
	if _, err := c.WriteTo(os.Stdout); err != nil {
		panic(err)
	}
}
```
