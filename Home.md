What is Cassandre ?
-------------------

Cassandre is a web application that allows you to store, explore and visualize your biological data. Any kind of table containing numbers can be inserted into Cassandre with no restrictions concerning the size or the headers. Annotations and metadata can also be added without any particular rules about their formats.

After storing your data, you will be able to search it accurately, retrieve and download your research, or visualize your data in many graphical representations such as histograms, box-plot, scatter-plot with a high degree of interaction between them.

Cassandre can be installed on your own computer or a server. You can then use it with your favorite web browser.

How does it work ?
------------------

The main structure that can be store into Cassandre is what we called a “dataset” which is basically a simple table with headers and row identifiers just like the ones you could create with Excel or OpenOffice. The files you upload can be either a spreadsheet or a [TSV file](https://fr.wikipedia.org/wiki/Tabulation-separated_values). Cassandre will always assume that the first line of your file contains your headers and the first column contains your row identifiers.

[[images/ExcelExample.png|alt=Example of a basic data spreadsheet]]

We will refer to the headers as “headers”, "column IDs" or just "columns" the first column containing the rows identifiers will be called “rows IDs” or just "rows" for the rest of this documentation, but keep in mind you can configure your own names to describe properly the content your file. See the [[configuration section|Configuration]] to know how to do that.

One of the most important feature is that you can also add metadata for the rows and columns. It’s nothing more than another table describing each gene or experiment per line. Metadata are also totally optional.

[[images/RowsMetadataExample.png|alt=Example of an annotation spreadsheet]]

Metadata for the columns are specific to a dataset, so you will be able to upload a metadata file with dataset file at the same time. 

[[images/DatasetStructure.png|alt=Schema of the dataset structure]]

However, rows metadata are global so there a specific section of the Cassandre interface to manage them. See the [Rows Metadata section](https://github.com/C3BI-pasteur-fr/Cassandre/wiki/rows-metadata) for further information.

[[images/MetadataStructure.png|alt=Schema of the rows metadata structure]]

You can configure a proper name for the rows metadata in the [configuration section](https://github.com/C3BI-pasteur-fr/Cassandre/wiki/configuration). Again, there is no restriction about the format of those tables, they can contain absolutely anything you want. The only obvious constraint is that the names of the rows and columns must be the same in both the dataset and its metadata, so pay attention to spelling !

This is all there is to know about the Cassandre data structure !
