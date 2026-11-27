# Graph Digitizer

Turn a picture of a graph into numbers. Load a screenshot or scanned plot, calibrate the axes, pick the points
(by hand or automatically by colour), and export the data as CSV.

**Everything runs in your browser. Nothing is uploaded, nothing is installed, and it works offline.**
It is a single HTML file with no dependencies.

![Graph Digitizer with a calibrated graph and 100 extracted points](docs/screenshot.png)

## Features

- **Axis calibration**: click two known points on each axis and type their values. Supports **log** X and/or Y axes.
- **Manual points**: click to add, right-click to delete the nearest point, `Ctrl/Cmd+Z` or *Undo*. A magnifier loupe helps place points exactly.
- **Auto-extract** after picking the series colour (with an adjustable tolerance and a live preview of what matched):
  - **Line / curve**: one point per pixel column, resampled to the number of points you choose
  - **Scatter markers**: the centre of each marker
  - **Bars (vertical / horizontal)**: top (or end) and base of each bar
- **Area tool**: drag a rectangle around the plot area so legends, axis labels and text are ignored.
- **Multiple series**, each with its own name and colour.
- **Export**: copy as CSV, or download `digitized_points.csv` (`series,x,y,base`).
- Zoom (wheel / buttons), pan (*Pan* tool, middle mouse or hold `Space`), touch friendly, light and dark theme.

## Quick start

**Use it online (GitHub Pages)**: after you enable Pages for this repository (*Settings → Pages → Deploy from branch → `main` / root*),
the app is served at `https://<your-username>.github.io/<repository-name>/`.

**Or use it offline**: download `index.html` from the [latest release](../../releases/latest) (or clone the repo) and open it in any modern browser (Chrome, Edge, Firefox, Safari).

## How to use

1. **Open image**: choose a PNG/JPG, or drag and drop it onto the canvas. Screenshots and photos of printed graphs work.
2. **Calibrate axes** (card 1): press *Set X1*, click a point on the image whose X value you know (an axis tick is ideal), and type its value.
   Repeat for *X2*, *Y1* and *Y2*. Pick two points that are far apart for the best accuracy. Tick *X log* / *Y log* for logarithmic axes.
   Until all four are set, the output is in pixels.
3. **Extract points** (card 2), either:
   - **by hand**: with the *＋ Points* tool active, click along the curve; or
   - **automatically**: choose a mode (*Line / curve*, *Scatter markers*, *Bars*), press *Pick colour* and click on the series in the image,
     tune the *Tolerance* until the preview covers only your series, then press *Run auto-extract*.
     Tip: draw an *Area* around the plot first to exclude the legend, axes and text.
4. **Add more series** with *+ New* (change the series name in the text box).
5. **Export** (card 3): *Copy CSV* or *Download CSV*.

Running auto-extract replaces the points of the *current* series only.

### Output format

```csv
series,x,y,base
series_1,0.02192986,2.043478,
series_1,0.1226446,2.193237,
```

`base` is only filled for bar charts (the value at the bar's base). Values are written with up to 7 significant digits.

## Accuracy notes

- Accuracy is limited by the image resolution and by how precisely you click the calibration points. Use the loupe and zoom in.
- Auto-extract needs the series to have a colour that is distinct from the background and from other elements; overlapping series of the same colour cannot be separated.
- Dashed lines, thick lines and anti-aliased edges are handled by the colour *Tolerance*; raise it if the line is broken, lower it if other elements are picked up.
- The sample in `docs/sample_graph.png` can be used to try the tool: the red curve is `y = 2 + 1.6·sin(0.8x) + 0.25x`.

## Privacy

The image is read into memory by your browser only; no network requests are made by the app.

## Contributing

Issues and pull requests are welcome. The whole app is the single file `index.html`.

## License

[MIT](LICENSE) © 2026 Rushikesh Amale
