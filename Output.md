BinaRena can output various files to support reporting analysis results.

While human-attended analyses

and to maximize reproducibility of them.

![menu](https://github.com/qiyunlab/binarena/assets/4396343/bfbb728b-72d0-4de4-af42-530811ef082d)


## Plot view

At any moment during BinaRena operation, the current view of a dataset can be exported into a [JSON](https://en.wikipedia.org/wiki/JSON) file, which records information needed to recover the same view. This includes the position and scaling factor of the viewport, the _x_- and _y_-axes, size, opacity and color of contigs (see [details](Plot#display-items)), contigs that are selected, masked, highlighted or focuses (see [details](Contigs)). You may consider this as a **checkpoint** or a **snapshot** that allows you to later resume the progress of an analysis.

To export the current view to a JSON file, click `Export view` in the context menu.

To recover the view from a JSON file, simply drag and drop it into the BinaRena interface.

A view file is specific to the original dataset, therefore it can only be recovered when the same dataset is already open. However, during the analysis of a dataset, you may save as many views as you want to record the important moments in your decision-making process. For example, to support the assignment of a group of contigs to a bin, you may pinch the screen to show these contigs, adjust display items properly, and highlight them from the background. Then click `Export view`.

Note: a view file does not contain binning results. See [below](#binning-results) for how to export binning results.

## Image file

An


## Binning results

### Current bin

### Current binning plan

### All binning plans

Exporting the entire data table.

## Program log

