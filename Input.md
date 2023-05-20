BinaRena works on an entire **[metagenomic](https://en.wikipedia.org/wiki/Metagenomics) [assembly](https://en.wikipedia.org/wiki/Sequence_assembly)**, i.e., a collection of [**contigs**](https://en.wikipedia.org/wiki/Contig) *. The information being handled is the properties of individual contigs. These can be customized prior to running BinaRena using your favorite metagenomics workflow. BinaRena also provides multiple [**scripts**](Scripts) to help generating them, together with an [**example**](../blob/master/examples/input.tsv).

- Note: This wiki does not differentiate **contigs**, **scaffolds**, or **long reads**. They all work in BinaRena.


## File input

To open an input file, simply drag and drop it into the BinaRena interface, or click `Open data` in the context menu to open a file upload window.

![open2](https://github.com/qiyunlab/binarena/assets/4396343/cb50d47c-eea4-4d23-989c-e14c95f590b3)

Any supported file formats will be automatically parsed by the program, including:

- Data table (TSV with 2 or more columns, and with header)
- Mapping file (TSV with 2 columns, with or without header)
- Views (snapshots) of a dataset (JSON format, see details)
- Plain text listing members of a feature group (see [details](Analysis#completeness--redundancy))

The first file opened in a fresh BinaRena window must be a **data table**. Then, during the analysis, you may **append** more files as needed by dragging and dropping them into the plot, or by clicking `Load data/view` in the context menu.

To work on **multiple** datasets simultaneously, just open multiple browser tabs.


## Data table

A **data table** (tab-delimited file, or [TSV](https://en.wikipedia.org/wiki/Tab-separated_values)) stores properties of contigs in an assembly. Here is an [example](../blob/master/examples/input.tsv).

<img width="796" alt="excel" src="https://github.com/qiyunlab/binarena/assets/4396343/a046296a-631c-4d73-b205-4c4b45bed6e4">

Each row represents one contig. The first column must be unique contig identifiers. The remaining columns are arbitrary properties. Empty cells will be treated as **missing** values.

The first data table opened in BinaRena defines all contigs in a dataset. Later, you may **append** more tables or mapping files to the dataset (see [above](#file-input)). They will be filtered to the **intersection** with the current contig list and merged into the current dataset.


## Data types

In loading a data table, BinaRena will prompt you to specify the data types of individual fields (columns):

<img width="360" alt="table" src="https://github.com/qiyunlab/binarena/assets/4396343/95c9bcc8-0b3e-4e34-8e14-d941702355ca">

Each field may be any of the following four types:

- **Numeric**(`n`): Such as length, coverage, GC%, etc. Can be either integers or floating point numbers.
- **Categorical**(`c`): Such as taxonomic groups, external binning plans, etc.
- **Feature set**(`f`): Features associated with each contig, such as genes. Should be written as comma-separated identifiers, such as "`dnaK,rpoB,ftsZ`".
- **Descriptive**(`d`): Arbitrary free text, such as comments.

BinaRena will "guess" the most appropriate data type of each field based on the data. But you should still review, and correct any place where the program isn't smart enough.

One way to avoid manual review every time you open the same dataset, is to append a type code to a field name following a pipe (`|`), such as "`genes|n`" and "`plasmid|c`", in the raw TSV file.


## Special columns

Two properties are treated specially in BinaRena: **length** (bp) and **coverage** (x) of contigs, as they will be used to calculate bin abundance and to normalize bin summary metrics. They can be specified under the "Sp" column of the data import window ("Len" and  "Cov"). BinaRena attempts to "guess" these two columns from the numeric columns based on their names (see [how](Plot#automatic-assignment)), but you still need to review, and correct if needed.

It is okay not to have either or both of these two columns in your dataset.

You can change these assignments later in the "Settings" window. This is useful when you explore a co-assembly with different coverage profiles of individual samples.


## Table view

During the analysis, you can click `Show data` from the context menu to open a window to browse the current dataset. Alternatively, when one or more bins are selected, you can click the <span>&#9707;</span> button in the bin table toolbar to browse the data of contigs **within** these bins.

<img width="768" alt="table" src="https://github.com/qiyunlab/binarena/assets/4396343/858ffcb8-5ee0-404c-8d00-b18c29dd30bd">

One may click the "cross" button floating on each column head to delete this column from the dataset.


## Table output

One may output a TSV file containing the entire data table by clicking `Export data` in the context menu. Or, one may output only information of contigs in selected bins by clicking `Export` in the table view. The output file can serve as the input file for future BinaRena run.

There are several reasons why you may want to do this.

1. The [data type codes](#data-types) will be appended to column names. In the future when you open this file, BinaRena will skip the data type selection window and directly load it to the view.

2. You can use BinaRena as a simple data processor to combine multiple contig properties by loading one file and appending more files.

Binning results will also be saved in the table output (one binning plan per categorical column). See [details](Binning).
