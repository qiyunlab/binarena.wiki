BinaRena can calculate several metrics to evaluate the goodness of bins as the user manipulates them in the interface.


## Binning confidence evaluation

BinaRena can evaluate the **confidence** of binning by calculating the [**silhouette coefficient**](https://en.wikipedia.org/wiki/Silhouette_(clustering)). Specifically, a silhouette coefficient measures how similar a contig is to other contigs in the same bin, as in contrast to contigs in other bins. It ranges from -1 (worst) to 1 (best).

The function can be triggered by selecting "**Evaluate**" in the dropdown menu of the bin panel.

![bin_menu](img/bin_menu.png)

It allows the user to select variables to be included in the calculation.

- Note: Only select variables that are presumably **homogeneous** in each bin (e.g., GC%, coverage, _k_-mer frequency). Don't select those that aren't (e.g., length of contig).

Then click "**Calculate**" to start calculation. When done, the mean silhouette coefficient of each bin and all bins will be displayed in a table.

![silhouette](img/silhouette.png)

Before pressing "done", one may check "save result to field" to save the calculated silhouette coefficient to a categorical field. BinaRena will automatically color the contigs using these values, from which one can immediately see which bins are of high overall confidences and which contigs are confidently belonging to their bins. This can guide the subsequent binning efforts.

![silh_color](img/silh_color.png)

One may also check "export result to file" to save the results (contig IDs, bin assignments and silhouette coefficients) to a TSV file.

- Be warned not to over-interpret silhouette coefficient. It is a widely-used metric for [cluster analysis evaluation](https://en.wikipedia.org/wiki/Cluster_analysis#Evaluation_and_assessment). However, other biological factors may also be important in the task of binning.


## Binning plan comparison

BinaRena compares two binning plans by calculating the [**adjusted Rand index**](https://en.wikipedia.org/wiki/Rand_index) (ARI), which measures the **consistency** between two grouping scenarios of the same dataset. Higher is better. Two identical plans have ARI = 1. Two random plans will have an ARI close to 0.

Select "**Compare**" in the dropdown menu of the bin panel, then select a categorical field (another binning plan) to perform this calculation. It is fast. The result will be displayed in a floating message box.

![rand](img/rand.png)


## Completeness & redundancy

BinaRena can calculate these two critical metrics **in real time** on user-selected contigs, as in contrast to classical methods which normally run after bins are already defined.

What are completeness and redundancy? Given a feature group as defined by its membership (i.e., it contains these _n_ features: _f_<sub>1</sub>, _f_<sub>2</sub>,... _f<sub>n</sub>_), **completeness** is the number / fraction of these features found in the selected contigs; **redundancy** (a.k.a., **contamination**) is the number / fraction of extra copies of these features present in the contigs.

To use this function, you first need to have a "feature set" column in the dataset (see [details](#data-types)). For example, this can be the KEGG ontology (KO) annotations of predicted genes on each contig:

```
k99_1 <tab> K00986
k99_3 <tab> K02117,K02122,K02124,K02123,K02119,K03439
k99_10 <tab> K18349,K18479,K00763,K07098,K04769
k99_39 <tab> K25232,K07729,K02871,K02996
k99_62 <tab> K00655
...
```

Then you need a separate file, which is a plain list of member features of a particular feature group. In this example, it is the KOs of the glycolysis pathway ([ko00010](https://www.genome.jp/entry/ko00010)).

```
K00844
K12407
K00845
K25026
K01810
...
```

Drag and drop this file into BinaRena. The program will recognize and prompt you to associate it with a feature set column.

<img width="300" alt="feature_group" src="img/feature_group.png">

Then, whenever there are some contigs selected, you can go to the summary panel's dropdown menu, select "Feature group", then select the feature group name. The program will report the completeness and redundancy values right away.

<img width="700" alt="comred" src="img/comred.png">

You can load an arbitrary number of feature groups for any number of feature set columns simultaneously. This lets you explore various biological questions with high flexibility.

BinaRena provides scripts for converting [CheckM](https://ecogenomics.github.io/CheckM/) lineage-specific marker genes into feature sets and feature groups, so that you can calculate the bin quality metrics **on the fly** in BinaRena. See [details](scripts#checkm-marker-genes).

- Warning: BinaRena does not consider feature interchangeability -- for example, both K00845 and K12407 encode for glucokinase and an organism may just need one of them. One should be cautious in defining feature groups and interpreting the resulting numbers.
