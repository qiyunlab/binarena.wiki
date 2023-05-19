### Display items

BinaRena is an interactive scatter plot of contigs, with five display items:

- **x-axis**, **y-axis**, **size** (radius of contig), **opacity** (alpha value), and **color**.

Each display item can be changed and tweaked in the **display panel**. When the user moves the mouse of an item, two buttons will emerge, one letting the user select a data transformation method, and the other letting the user display a legend.

What data should be assigned to these five display items? Well, be creative. Many pieces of information are useful for exploring metagenomes and binning contigs. Examples are GC x coverage, abundance profile by sample, _k_-mer frequency-based dimensionality reduction (BinaRena has [scripts](scripts) for generating this), taxonomic assignment, functional capacity, etc, etc. Toggle these properties to gain a better understanding of your data.

### Automatic assignment

When a dataset is loaded, BinaRena attempts to make the best guess of appropriate display items based on the names and types of individual fields. Specifically, it will look for these keywords in the column names:

- **_X_-axis** (numeric): `x`, `xaxis`, `x1`, `axis1`, `dim1`, `pc1`, `tsne1`, `umap1`, etc.
- **_Y_-axis** (numeric): `y`, `yaxis`, `x2`, `axis2`, `dim2`, `pc2`, `tsne2`, `umap2`, etc.
- **Length (bp)** (numeric): `length`, `size`, `len`, `bp`, etc.
- **Coverage (x)** (numeric): `coverage`, `depth`, `cov`, etc.
- **GC content (%)** (numeric): `gc`, `g+c`, `gc%`, `gc-content`, etc.
- **Taxonomy** (categorical): `phylum`, `class`, `order`, `family`, `genus`, etc.

The matching process is case-insensitive. Suffixes after common delimiters (" ", "/", "_", ".") are stripped. For example, `Length (bp)` and `size_of_scaffold` will be recognized as **length**.

If all columns are found, BinaRena will render _x_- and _y_-axes in linear scale, length as marker size (radius) in cube root scale (because a sphere's volume is proportional to the cube of radius), coverage as marker opacity in square root scale, and highest taxonomic group as marker color.

If _x_- and/or _y_-axes are not found, the program will render a length by coverage plot.

If none is found, the program will take the first two numeric columns as _x_- and/or _y_-axes.

It's very likely that BinaRena is not smart enough to hit the desired view. You will need to tweak the display items as needed.

### Legends and data scaling

BinaRena provides interactive legends to inform the user of the (**numeric**) data. Move the mouse over the legend to see the original value in real time. Meanwhile, two brackets will show up at the edges of the legend. Drag them to modify the displayed range of data. The lower limit is clickable. It lets the user toggle between zero or minimum value in the data.

<img width="254" alt="legends" src="https://github.com/qiyunlab/binarena/assets/4396343/a03aae4a-b77a-41c2-9a14-e0e3ca243458">

### Data transformation

Biological data are usually highly skewed. To effectively display them, proper [transformation](https://en.wikipedia.org/wiki/Data_transformation_(statistics)) is usually necessary. BinaRena provides various transformation methods that can be easily selected from a dropdown menu next to the field selection box.

<img width="68" alt="scale" src="https://github.com/qiyunlab/binarena/assets/4396343/8a872ed0-e48d-4095-a8a5-05496a413c6f">

Specifically, BinaRena supports the following transformations:

- Square, cube, 4th power.
- Square root, cube root, 4th root.
- Logarithm and exponential.
- [Logit](https://en.wikipedia.org/wiki/Logit) and [arcsine](https://en.wikipedia.org/wiki/Binomial_proportion_confidence_interval#Arcsine_transformation) (for proportion data).
- [Ranking](https://en.wikipedia.org/wiki/Ranking#Ranking_in_statistics).

Note: Certain values may become invalid after certain transformation. For example, zero and negative numbers cannot be log-transformed. In such cases, the contigs will be displayed using the default setting (e.g., color is gray).

### Color coding

The color panel has an additional dropdown menu to let the user choose from multiple standard color palettes.

<img width="395" alt="palettes" src="https://github.com/qiyunlab/binarena/assets/4396343/0f382953-2bce-4ea8-8526-b4c86626bc00">

For **categorical** data, BinaRena automatically identifies and colors the **most frequent** categories in the dataset, while leaving all remaining categories in black. One may use the floating <span>&plus;</span> and <span>&minus;</span> buttons to increase / decrease the number of colored categories.

<img width="240" alt="color_cat" src="https://github.com/qiyunlab/binarena/assets/4396343/ba01d70e-8cdf-43ac-91e6-f6096fec4a28">

### Image export

The plot rendered by BinaRena can be exported as an image file. There are two options for doing this:

1. Press `P` or click the <span>&#10047;</span> (flower) button to take a screenshot of the current view and save as a [PNG](https://en.wikipedia.org/wiki/Scalable_Vector_Graphics) (portable network graphics) file.

2. Mouse over the <span>&#10047;</span> button and select "SVG" in the expanded menu. This will generate an 
[SVG](https://en.wikipedia.org/wiki/Scalable_Vector_Graphics) (scalable vector graphics) file. It is a vector image therefore it can be further edited in vector image editing programs, such as [Inkscape](https://inkscape.org/). Compared with PNG which is a bare screenshot, the SVG image has _x_- and _y_-axes ticked, labeled, and aligned to "nice" tick numbers, and legends (size, opacity and/or color) displayed in the plot. It is suitable for further processing to generate publication-quality figures.

<img width="553" alt="svg" src="https://github.com/qiyunlab/binarena/assets/4396343/9ba155af-c06e-4f7f-a766-b2ee4cf154ea">
