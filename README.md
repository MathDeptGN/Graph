# Graphing Studio

**[Open Graphing Studio](https://mathdeptgn.github.io/Graph/)** · No student login required.

A browser-based grapher for exploring math, making figures for assignments, and building classroom worksheets. It opens on a blank Cartesian grid. Use the **Graph type** menu in the top bar to switch among six workspaces.

[Quick start](#quick-start) · [Cartesian](#cartesian) · [Polar](#polar) · [Complex plane](#complex-plane) · [Logarithmic](#logarithmic) · [Number line](#number-line) · [Statistics](#statistics) · [Saving and exporting](#saving-and-exporting)

## Quick start

1. Under **Plots**, type `y=x^2` into **Equation**. The preview updates as you type.
2. Click **Add plot** to add another curve. Try `y=2x+3` on the same grid. Use **Duplicate** to keep a plot's settings while making a variation, or **Hide plot** to take it off the graph without deleting it.
3. Use **Download PNG** to get an image for an assignment or worksheet. Use **Save project** if you want to reopen and edit the graph later.

### Entering math

| To enter | Type |
| --- | --- |
| A power or a grouped expression | `x^2`, `(x-2)^3` |
| A square root, cube root, or absolute value | `sqrt(x+1)`, `cbrt(x-2)`, `abs(x)` |
| A constant or trig function | `pi/3` or `π/3`, `sin(x)` |
| A logarithm | `ln(x)` for natural log, `log(x)` for base 10 |
| A product or fraction | `2*x`, `(x+1)/(x-2)` |

Click a math field before using the **Special Characters** panel. Parentheses make the intended order of operations clear. Trig uses radians; append `°` to an angle written in degrees, such as `sin(30°)`. The `%` operator means **remainder**, not percent.

## Cartesian

### Equations, inequalities, and special plots

| Plot type | Example and where to put it |
| --- | --- |
| Equation / function / inequality | Enter `y=abs(x-2)`, `x=4-y^2`, `x^2+y^2=16`, or `y<=2x+1` in **Equation**. |
| Points / scatter | Enter `(-2,3); (1,-2)` in **Closed points** and `(3,1)` in **Open points**. An open point masks the curve beneath it. |
| Polygon | Enter `(0,0); (4,0); (1,3)` in **Vertices**. Enter vertices in the order you want them connected. |
| Vector | Enter `(1,1); (4,3)` in **Start and end**. Drag the two ends on the preview to move them independently. |
| Parametric curve | Enter `3cos(t)` in **x(t)** and `2sin(t)` in **y(t)** for an ellipse. The default t interval is 0 to 2π. |
| Slope field | Enter `x-y` in **dy/dx**. |
| Shade between curves | Enter `x^2` as the lower curve and `4` as the upper curve. Set **Input from** to `-2` and **Input to** to `2`. |

### Bounds, endpoints, and holes

- **Input from** and **Input to** restrict one plot without changing the grid. The input is x for `y=f(x)`, y for `x=f(y)`, and t for a parametric curve. For a piecewise graph, add one plot per piece and set its bounds separately.
- Open **Style & endpoints** to choose open or closed ends, arrows, or no marker. **Auto** shows continuation arrows when an unrestricted curve leaves the grid. Entered finite bounds do not get automatic continuation arrows.
- Drag a visible restricted endpoint to change its input bound. Hold **Shift** for finer adjustments. Use **Style & endpoints** to change line style and width, endpoint size and color, open-circle outline thickness, or arrow size. Endpoint color follows plot color until you change it separately; use the chain icon to relink them.
- Use **Holes** under **Style & endpoints** to exclude inputs from an explicit function. For `y=(x^2-4)/(x-2)`, enter `2` in **Holes** to mark an open circle at (2, 4). Separate multiple inputs with commas. A vertical asymptote does not get an open circle because it has no matching finite limit.

### Grid and worksheet labels

Under **Grid**, set x and y bounds and spacing independently. **Label every nth line** changes how often numbers print without removing grid lines. Axis-name size and tick-number size have separate controls. Use **Background & Colors** for paper, axes, grid color, and grid weight. Use **Plot Size & Margins** for output dimensions, margins, and PNG resolution.

You can drag either end of a visible axis to change only that bound. The pan-and-zoom toggle below the preview is off by default; enable it if you want to drag the whole view or scroll to zoom.

Use **Annotations** for text on the grid. Drag it to move it, use the corner handle to resize it, and use the top handle to rotate it. Hold **Shift** while rotating to snap to 15° steps. Use **Captions** for the title, footer, left, and right text in the margin. Drag captions to reposition them or use their corner handle to resize them.

## Polar

- **Polar equation:** Enter `4sin(3θ)` in **Radius r(θ)**. **Angle from** and **Angle to** control how much of the curve is drawn. Enter `pi/3` for radians or `60°` for degrees. **Angle labels** changes the displayed unit, not how a bare number is interpreted.
- **Trace curve:** Turn it on, then drag **Trace angle**. The preview gives θ, the signed radius, and the plotted point. Try `2cos(θ)` at θ = π. The angle ray points left, but r = −2 puts the point two units to the right of the origin.
- **Shade between curves:** For `4sin(3θ)`, keep the regular plot bounds, set the second radius to `0`, and set the shade angles to `0` and `60°` to fill one petal. Enter a nonzero second radius to shade between two curves, and adjust **Shade opacity**. The shade interval is clipped to the plot's angle interval.
- **Points and radial segments:** Enter points as `(radius, angle)`, for example `(3, pi/4); (-2, 90°)`. For a radial segment, enter one angle and the starting and ending radii. Use **Grid** to adjust outer radius, ring spacing, spoke spacing, and angle labels.

## Complex plane

The horizontal axis is real and the vertical axis is imaginary. The **Type** menu on each plot defaults to **Vectors**.

| Type | Try this |
| --- | --- |
| Vectors | `3+4i` draws a vector from zero. Use `1+i → 4+5i` to give both a start and an end. |
| Modulus circles | `1+2i : 3` draws a circle of radius 3 centered at `1+2i`. Use `0 : 5` for the set of points with modulus 5. |
| Points | Enter `3-2i; (1, 4)` in a closed- or open-points box. Separate entries with semicolons or new lines. |

Turn on **Show modulus and angle** for a vector if you want the length and angle marked. For `3+4i`, the app shows a length of 5 and an angle of about 53.13°. Switch to radians if needed. For a vector with a nonzero start, the measurements describe its displacement from start to end.

## Logarithmic

Choose a layout under **Axis scales**: **Semilog y (linear x)**, **Semilog x (linear y)**, or **Log–log**. Log axes use base 10. Only positive values can be shown on a log axis; a linear axis can still include zero and negatives.

- With log y, try the function `y=10^(x/2)`. With log–log, try `y=x^2`. Enter the ordinary equation; the app handles the axis scale.
- A **Points / scatter** plot takes pairs such as `(1,10); (2,100); (3,1000)`. Use separate boxes for open and closed points, or choose to connect the closed points.
- Add a **Reference line** to mark an x or y value. In **Grid**, choose powers of ten or ordinary numbers for tick labels, and toggle minor log grid lines.

## Number line

Enter inequalities or interval notation directly. Use semicolons or `∪` for a union.

| Example | Result |
| --- | --- |
| `-2 < x <= 4` | Open at −2, closed at 4 |
| `(-∞,-2) ∪ [1,4]` | A ray and a separate interval |
| `x ≠ 3` | Two rays with an open point at 3 |
| `[3/2, sqrt(5))` | An interval with exact fractional and radical endpoints |

Use **Open points** and **Closed points** for individual values. Add more plots and choose a **Placement** above or below the axis (right or left on a vertical number line) to compare solutions. Turn on **Show endpoint labels** to print exact inputs such as 3/2 and √5 even when they fall between ticks. The labels are off by default and export with the graph when enabled. Grid options include orientation, tick spacing, decimals, fractions, and multiples of π.

## Statistics

Choose **Plot type**, then enter one or more **Data sets**. For one-variable data, use commas, spaces, or new lines. For repeated values, `4_3` means three copies of 4.

- **Dot plot:** Try `1, 2, 2, 3, 3, 3, 5`. Repeated values stack above the same number.
- **Histogram:** Set **Bin width** and **First bin starts at**, or leave them automatic. Choose counts, relative frequency, or percent for bar heights. A value on a shared bin edge belongs to the bin on its right.
- **Box plot:** Min–max whiskers are the default. Switch **Whiskers** to **1.5 × IQR (mark outliers)** to draw whiskers to the most extreme observations inside the fences and show outliers separately. Try `1,2,3,4,5,6,7,20`. In IQR mode, the right whisker ends at 7 and 20 is marked separately. Quartiles are the medians of the lower and upper halves, excluding the overall median for odd sample sizes.
- **Scatter plot:** Enter `(1,3); (2,5); (3,7)` or paste two columns from Excel or Google Sheets into **x and y data**. Check **Skip first row** if you included column names. Turn on **Show best-fit line** for a least-squares line, then optionally **Show equation and r²**. Both are off by default, so you can make a worksheet with the points alone.

## Saving and exporting

| Control | Use it to… |
| --- | --- |
| **Undo / Redo** | Reverse or restore recent edits. Each graph type keeps its own undo history during the session. |
| **Download PNG** | Insert the graph into a worksheet, slide, or assignment as an image. |
| **SVG** | Export a vector image that stays sharp when enlarged. |
| **Copy image** | Paste a graph directly into another app when the browser allows it. Use PNG if clipboard access is blocked. |
| **Save project / Open project** | Save or reopen an editable JSON file for the active graph type. Save each workspace separately if you want to keep more than one. |
| **Save as default grid** | Remember the current grid setup for this graph type in this browser. It does not save your plots as the startup graph. |
| **Save Grid / Saved Grid Designs** | Name a reusable grid style, then apply it or delete it later. A named design does not replace the startup default. |
| **Blank grid / Full reset** | Clear the current graph or start over completely, respectively. Full reset asks for confirmation and clears saved settings and designs across all graph types in this browser. It does not delete downloaded files. |

Switching graph types keeps each workspace's current work while the page stays open. Save a project before closing or refreshing the page. Saved defaults on one computer, browser, or offline copy do not automatically become defaults on another.

For a worksheet, name your frequently used grid under **Save Grid** and leave answer overlays (such as exact endpoint labels or the equation of a best-fit line) off until you need the key. In Cartesian, **Default grid options → Export defaults** and **Import defaults** transfer a preferred startup grid separately from project files.

### If the graph is missing

- Check the selected **Graph type**, the plot type, and whether **Hide plot** is on.
- Look at the input limits and the grid bounds. A valid curve can be outside the viewing window. On log axes, also check that the values on the log-scaled axes are positive.
- If the expression is flagged, check grouping and use explicit multiplication such as `2*x`. For scatter data pasted with column names, enable **Skip first row**.

## Offline use and site maintenance

Download **index.html** from this repository and open it in a browser to use the app offline. Keep the HTML and any saved project files you want to reopen. The live and offline copies have separate browser settings.

The public site uses GitHub Pages with **main → /(root)** as its publishing source. To update the app, replace the root `index.html` and leave this `README.md` alongside it. If the public URL shows the README instead of the grapher, check that the HTML file is named exactly `index.html`, then check the latest Pages deployment under **Actions**.
