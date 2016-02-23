What is Cassandre ?
-------------------

Cassandre is a web application that allows you to store, explore and visualize your biological data. Any kind of table containing numbers can be inserted into Cassandre with no restrictions concerning the size or the headers. Annotations and metadata can also be added without any particular rules about their formats.

After storing your data, you will be able to search it accurately, retrieve and download your research, or visualize your data in many graphical representations such as histograms, box-plot, scatter-plot with a high degree of interaction between them.

Cassandre can be installed on your own computer or a server. You can then use it with your favorite web browser.

How does it work ?
------------------

The main structure that can be store into Cassandre is what we called a “dataset” which is basically a simple table with headers and row identifiers just like the ones you could create with Excel or OpenOffice. Cassandre will always assume that the first line of your file contains your headers and the first column contains your row identifiers.

[[images/ExcelExample.png|alt=Example of a basic data spreadsheet]]

In most uses cases, headers would be experiment names and row identifiers would be gene names. For this reason we will refer to them as “experiments” and “genes” for the rest of this documentation, but keep in mind that this is not a necessity and you could have any kind of names in those cells to describe your data.

One of the most important feature is that you can also add metadata for the genes and experiments. It’s nothing more than another table describing each gene or experiment per line.

[[images/AnnotationsExample.png|alt=Example of an annotation spreadsheet]]

In Cassandre, metadata for the genes will be called “Annotations” and those for the experiments will be simply called “Metadata” (how fancy). Again, there is no restriction about the format of those tables, they can contain absolutely anything you want. The only obvious constraint is that the names of the genes and experiments must be the same in both the dataset and its metadata, so pay attention to spelling !

Here is a fancy figure to sum up :

[[images/DataStructure.png|alt=Schema of the Cassandre main data structure]]

Don’t forget that annotations and metadata are totally optional.

This is all there is to know about the Cassandre data triptych !
