## Main interface

The main interface of BinaRena is an interactive scatter plot. It focuses on the display while minimizing other visual elements to let the user concentrate on the research task. Panels can be expanded / hidden on demand. Most functions (buttons) are only visible when the user moves the mouse over relevant items.

The default interface when the program starts.

<img src="https://github.com/qiyunlab/binarena/assets/4396343/928962d1-2571-4e76-a4b2-c2aef0becd5e" width="394">

The fully expanded main interface of BinaRena.

<img src="https://github.com/qiyunlab/binarena/assets/4396343/cf65873d-a2e0-45c1-8777-e72ffd55ced7" width="840">


## Mouse and keyboard shortcuts

The BinaRena interface is like a [**digital map**](https://www.google.com/maps) and is very intuitive. While operations can be triggered through the graphical interface, the following basic operations are most convenient by using your mouse and keyboard.

- Drag the plot or use arrow keys (<code>&larr;</code>, <code>&uarr;</code>, <code>&rarr;</code> and <code>&darr;</code>) to move around.
- Zoom in/out: Mouse wheel, or use `=` and `-`.
- Press `0` to reset the plot view.

Contig operations:

- Click a contig to **select** it. Hold `Shift` and click to select multiple contigs.
- Click a selected contig to unselect it. Hold `Shift` and click to unselect multiple contigs.
- Press `Enter` to enter **polygon selection** mode. Then use mouse clicks to draw a polygon to contain multiple contigs. Press `Enter` again to complete selection. Hold `Shift` while pressing the second `Enter` to add contigs to the existing selection.
- Press `Delete` or `Backspace` to **mask** selected contigs. Press `Z` to undo.
- Press `L` to **highlight** selected contigs.
- Press `F` to **focus** on (hide all but) selected contigs.

Bin operations:

- Press `Space` to **create a new bin** from selected contigs.
- Click a **bin name** to select it and all member contigs. Click it again to edit its name. Hold Shift and click to select multiple bins.
- Press `.` (`>`) to **add** selected contigs to the current bin, press `,` (`<`) to **remove** selected contigs from the current bin, press `/` to **update** the current bin with selected contigs (i.e., replace its content).


## Widget buttons

A few buttons in the bottom left corner trigger operations on the data:

<img src="https://github.com/qiyunlab/binarena/assets/4396343/5a67d520-6344-43fc-a8f7-a76576e59ba8" width="192">

- <span>&vellip;</span> (3 dots): Settings window.
- <span>&#10047;</span> (flower): Export image (PNG or SVG).
- <span>&#11040;</span> (polygon): Select contigs with a polygon.
- <span>&empty;</span> (empty set): Mask (hide) selected contigs.
- <span>&#9673;</span> (solid circle): Highlight selected contigs.
- <span>&#8889;</span> (cross): Focus on selected contigs.
