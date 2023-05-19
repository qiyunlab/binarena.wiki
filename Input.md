### Data table

BinaRena works on an entire **metagenomic assembly**, i.e., a collection of **contigs** (note: this document does not differentiate contigs, scaffolds, or long reads). The information being handled is the properties of individual contigs.

The input file format is a **data table** (tab-delimited file, or [TSV](https://en.wikipedia.org/wiki/Tab-separated_values)) that stores properties of contigs (scaffolds) in an assembly. Here is an [example](examples/input.tsv).

<img width="796" alt="excel" src="https://github.com/qiyunlab/binarena/assets/4396343/a046296a-631c-4d73-b205-4c4b45bed6e4">

Each row represents one contig. The first column must be unique contig identifiers. The remaining columns are arbitrary properties. Empty cells will be treated as **missing** values.

To **load** a dataset, simply **drag and drop** the data file into the blank program window.

To **append** additional data to an opened dataset, just drag and drop more files. They will be filtered to match the current contig IDs (first column).

To work on **multiple** datasets simultaneously, just open multiple browser tabs.

Also check out these [Python scripts](scripts) which help with data preparation.

### Data types

Once a data table is loaded, BinaRena will prompt you to specify the data types of individual fields (columns):

<img width="360" alt="table" src="https://github.com/qiyunlab/binarena/assets/4396343/95c9bcc8-0b3e-4e34-8e14-d941702355ca">

Each field may be any of the following four types:

- **numeric**(`n`): Such as length, coverage, GC%, etc. Can be either integers or floating point numbers.
- **categorical**(`c`): Such as taxonomic groups, external binning plans, etc.
- **feature set**(`f`): Features associated with each contig, such as genes. Should be written as comma-separated identifiers, such as "`dnaK,rpoB,ftsZ`".
- **descriptive**(`d`): Arbitrary free text, such as comments.

BinaRena will "guess" the most appropriate data type of each field based on the data. But you should still review, and correct any place where the program isn't smart enough.

One way to avoid manual review every time you open the same dataset, is to append a type code to a field name following a pipe (`|`), such as "`genes|n`" and "`plasmid|c`", in the raw TSV file.

### Special columns

Two properties are treated specially in BinaRena: **length** (bp) and **coverage** (x) of contigs, as they will be used to calculate bin abundance and to normalize bin summary metrics. They can be specified under the "Sp" column of the data import window ("Len" and  "Cov"). BinaRena attempts to "guess" these two columns from the numeric columns based on their names (see [how](#automatic-assignment)), but you still need to review, and correct if needed.

It is okay not to have either or both of these two columns in your dataset.

You can change these assignments later in the "Settings" window. This is useful when you explore a co-assembly with different coverage profiles of individual samples.

### Table view

During the analysis, one can click `Show data` from the context menu to open a window to browse the current dataset. Alternatively, when one or more bins are selected, one can click the <span>&#9707;</span> button in the bin table toolbar to browse the data of contigs **within** these bins. Click `Export` to save the data table as a TSV file.

<img width="768" alt="table" src="https://github.com/qiyunlab/binarena/assets/4396343/858ffcb8-5ee0-404c-8d00-b18c29dd30bd">