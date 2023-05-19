### Contig selection

In the interactive scatter plot, one can simply click circles (**contigs**) to select them. Hold `Shift` and click to select multiple. Click selected ones to unselect them.

A more efficient may is to press `Enter` or click the <span>&#11040;</span> button in the corner to enter the **polygon** selection mode.

Then one can click on the plot to draw a polygon to contain contigs of interest. When done, press `Enter` again and these contigs will be selected.

<img width="304" alt="polygon" src="https://github.com/qiyunlab/binarena/assets/4396343/91310c45-b247-42bc-ac00-aba1c3ce1ad3">

Hold `Shift` when finishing selection will add the contigs to the current selection.

### Contig masking

One can press the `Delete` key or click the <span>&empty;</span> button in the corner to **mask** currently selected contigs. These contigs will disappear from the plot. They will also be excluded from subsequent operations (e.g., they cannot be selected, nor can they influence calculation of metrics). This function is useful for cloaking unwanted contigs during binning.

<img width="204" alt="mask" src="https://github.com/qiyunlab/binarena/assets/4396343/4daa40a5-b93d-4851-865b-96b4a91e882f">

The masked contigs are not deleted from the dataset. They can be released back to the view by clicking the <span>&times;</span> button.

One can also press `Z` or click the <span>&#8617;</span> button to **undo** previous masking operations one by one. The program allows a total of 50 regrets.

- Note that masked contigs will not be immediately deleted from bins. One can click the <span>&empty;</span> button in the bin table toolbar to remove masked contigs from all bins.

### Contig highlighting

One can press the `L` key or click the <span>&#9673;</span> button in the corner to **highlight** currently selected contigs. Moreover, one may select one of multiple highlight colors from the menu.

<img width="350" alt="highlight" src="https://github.com/qiyunlab/binarena/assets/4396343/6bb4319d-55d2-49cb-b6ef-50f0f2f8aceb">

The highlight will stay with the contigs no matter how the layout and display items change, until the user clicks the <span>&times;</span> button next to each color to release them.

Highlighting will not affect binning, search, calculation and operations. It serves as a visual annotation of contigs to make them noticeable to the user.

### Contig focusing

Press the `F` key or click the <span>&#8889;</span> (cross) button in the corner to **focus** on selected contigs. That is, all but these contigs will be hidden, allowing you to concentrate on them. When you complete working on these contigs, press `F` again and bring back all other contigs.

### Contig summary

BinaRena displays a summary of properties of the select contigs in real time to let the user see what's included. Each row represents a field. When the user moves the mouse over a row, a mini control panel will show up.

<img width="330" alt="info" src="https://github.com/qiyunlab/binarena/assets/4396343/f391c588-c5bd-4a73-8b0e-9a6ceb2f32da" >

When multiple contigs are selected, the displayed value of **numeric** fields is calculated using either **mean** (<span><i>x&#772;</i></span>) or **sum** (<span>&Sigma;<i>x</i></span>) of the contigs, optionally **weighted** by another variable. BinaRena attempts to "guess" the most relevant metric for each column. For example, "length" should be the sum of lengths of all contigs, whereas "coverage" should be the average of coverages of the contigs, weighted by contig length. One can mouse hover the displayed value to see how it is exactly calculated, and tweak the metrics (in case BinaRena didn't guess right).

For **categorical** columns, the displayed category is the **majority-rule** category, if there are multiple options (i.e., the selected contigs are a mixture), determined by weighting against the contig length (one can tweak this). The relative frequency of the main category is displayed in the parentheses. If no category is over half, the row will be displayed as "ambiguous", while the most frequent category can be found in the tooltip during mouse hovering.

One may click the <span>&#9684;</span> button in each row to display a histogram of the distribution of this variable in a [mini plot](#mini-plot).

### Contig searching

The **Search** panel offers functions to search the assembly for contigs that match given criteria.

For numeric fields, enter (or leave empty) maximum and minimum thresholds. Click the boundaries to toggle between exclusion (`()`) and inclusion (`[]`).

<img width="280" alt="search_num" src="https://github.com/qiyunlab/binarena/assets/4396343/edba8e36-48f6-418f-8d5b-ad14b544b7a8">

For categorical, feature set and descriptive fields, enter a keyword to search. The keyword box can auto-complete based on current categories and features. Click `Aa` to toggle case sensitivity and `""` to toggle whole/partial matching.

<img width="280" alt="search_cat" src="https://github.com/qiyunlab/binarena/assets/4396343/40526a2b-660d-4dea-9f57-f6dfdb3a1c2d">

For feature set fields, the whole contig will match as long as any feature on it matches.

### Mini plot

The **mini plot panel** displays an interactive **histogram** of a user-chosen variable of the selected contigs. Mouse over the bars to display the range and size of them. Click `log` to apply log-transformation. Click `+` and `-` to increase / decrease the number of bars.

One may use mouse **dragging** to select a range of bars. The contigs will be filtered down to the selected range.

<img width="326" alt="miniplot" src="https://github.com/qiyunlab/binarena/assets/4396343/4aec2f12-a428-42e6-805c-3f6a8b0bfa7c">

This miniplot facilitates the user to observe the distribution of the variable in a set of contigs, and further perform filtering based on the observation. For example, one may remove **contaminants** from a bin which appear to be outliers in the histogram; one may also separate two **closely related strains** which show a bimodal distribution in the histogram.
