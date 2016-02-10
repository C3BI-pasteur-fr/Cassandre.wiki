What is Cassandre ?
-------------------

Cassandre is a web application that allows you to store, explore and
visualize your biological data. Any kind of table containing numbers can be
inserted into Cassandre with no restrictions concerning the size or
the headers. Annotations and metadata can also be added without any
particular rules about their formats.

After storing your data, you will be able to search it accurately,
retrieve and download your research, or visualize your data in many
graphical representations such as histograms, box-plot, scatter-plot
with a high degree of interaction between them.

Cassandre can be installed on your own computer or a server. You can
then use it with your favorite web browser.

How does it work ?
------------------

The main structure that can be store into Cassandre is what we called a
“dataset” which is basically a simple table with headers and row
identifiers just like the ones you could create with Excel or
OpenOffice. Cassandre will always assume that the first line of your
file contains your headers and the first column contains your row
identifiers.

p=. {{thumbnail(DOC\_ExcelExample.png, size=300, title=Spreadsheet
example)}}

In most uses cases, headers would be experiment names and row
identifiers would be gene names. For this reason we will refer to them
as “experiments” and “genes” for the rest of this documentation, but
keep in mind that this is not a necessity and you could have any kind of
names in those cells to describe your data.

One of the most important feature is that you can also add metadata for
the genes and experiments. It’s nothing more than another table
describing each gene or experiment per line.

p=. {{thumbnail(DOC\_AnnotationsExample.png, size=300, title=Annotations
example)}}

In Cassandre, metadata for the genes will be called “Annotations” and
those for the experiments will be simply called “Metadata” (how fancy).
Again, there is no restriction about the format of those tables, they
can contain absolutely anything you want. The only obvious constraint is
that the names of the genes and experiments must be the same in both the
dataset and its metadata, so pay attention to spelling !

Here is a fancy figure to sum up :

p=. ![]({width:50%}DOC_DataStructure.png)

Don’t forget that annotations and metadata are totally optional.

This is all there is to know about the Cassandre data triptych !

Datasets
--------

The first thing to do when you start Cassandre is to fill it with data.
The “Datasets” tab will lead you to the section designed to manage
everything about (spoiler alert) datasets. If you are using Cassandre
for the first time, the page may indicates there is no data in it.

p=. {{thumbnail(DOC\_DatasetsPage.png, size=300, title=Datasets page)}}

### Add a new dataset

To add a new set of data, go to the “Add a new set” section. The little
form allows you to add a file in different formats as displayed beneath
the browse button. Then you can modify the name of this set and add a
description to help you remember what it is later. Here we choose to
upload a TSV file called rpl.txt, rename it in just rpl and add a short
description.

p=. {{thumbnail(DOC\_AddSEt.png, size=300, title=Add a new set)}}

Then you have three buttons to handle your file:

-   **Send** will send the file to the Cassandre database if everything
    is OK. Otherwise, an error message may appear.
-   **Display** will display the content of the file, allowing you to
    check it if you want to. Note that this only displays the content in
    the browser, the file is **NOT** sent and stored. For more
    information about the display table, check this chapter:
    [[*Documentation*\#Results-table|Results table]]
-   **Reset** will erase the form properly.

After sending the file, if everything went well, a success message will
appear and the dataset will be shown in the list above.

### Manage the datasets list

The “Datasets” list allows you to do everything you need with your
datasets.

p=. {{thumbnail(DOC\_SetUploaded.png, size=300, title=Dataset
successfully uploaded)}}

Let’s make a list of all the buttons, fields and components you can
interact with in order to manipulate your datasets the way you want:

-   **The Show all button** shows all the datasets that have been
    previously hidden and the buttons to do or undo it. This is useful
    to lighten the list when you are no longer interested in a dataset
    but don’t want to remove it completely.
-   **The filter bar** allows you to filter the list by entering a
    dataset name or posted date, even incomplete, in order to reduce the
    list when there is too many sets.
-   **The check boxes** are used to select a dataset to explore it later
    in the search sections. Unchecked datasets will be ignored when
    searching for data. This way you can decide which data you’re
    interested into without hiding or removing a dataset completely. You
    can click on the entire line to check a set, not only on the check
    box. For further about the role of this selection, see the chapter
    below: [[*Documentation*\#Search-experiments|Search experiments]]
-   **Name** correspond to the name of the dataset.
-   **The description** you provided before the upload can be seen if
    you leave your cursor on the dataset line for a second.
-   **Posted date** is the date of insertion of this dataset into
    Cassandre. This is generated automatically and cannot be changed.
-   **The edit button** opens a little form to easily modify your
    dataset name and description.
-   **The remove button** will delete a dataset from Cassandre. A
    message will ask you to confirm before deleting everything. This is
    not recoverable so be sure of what you do.

### Database information

This panel shows you some statistics about your datasets such as the
number of sets and the total number of different genes and experiments
in those sets. It also indicates how much of sets, genes and experiments
are currently selected based on what is checked in the datasets list.

p=. ![Database information](DOC_StatsPanel.png "Database information")

Explore data
------------

Once you have uploaded your first sets, time to explore it.

### Search experiments

The tab “Search experiments” will show you a single search bar that do
everything. Start to type an experiment name and a list of experiment
matching what you are typing will appear.

p=. {{thumbnail(DOC\_SearchExperiments.png, size=300, title=Search for
experiments)}}

The list you obtain this way, is actually the experiments (the headers)
of the dataset you just uploaded, filtered by the criteria you entered
in the search bar. Only the experiments names matching the word or
letters you entered will be displayed.

The important thing to understand here is that only the experiments of
the datasets you selected in the Datasets section will be searched and
possibly shown. This is designed to not overwhelm you with experiments
of datasets you are not interested in so you can easily access to what
you want.

Once the selection you made interests you, click on the select button to
store the list of experiments of the side menu. The name of the list
will be the criteria you entered in the search bar. If you click on it,
you will retrieve the experiments you selected.

p=. {{thumbnail(DOC\_ExpListSelected.png, size=300, title=When a list of
experiments is selected)}}

As you can see, you actually select **groups of experiments** with this
research. This is designed to allow you to create “thematic” groups of
interests. This way, you can easily and quickly switch, select, or
deselect experiments when you want to explore your data, display results
or create some graphs.

Of course you can create many lists of experiments even if one of them
appears more than one time.

Another list that appeared after you uploaded your dataset is the genes
list. It contains all the genes of the datasets you selected in the
Datasets section. Remember that they correspond to the first columns of
the datasets.

**Concerning the lists :**

-   **The blue badge** indicates the total number of elements in this
    list.
-   **The green badge** indicates the number of selected elements in the
    list.
-   **The cross** allow you to remove the list.

**Concerning the genes list :**

-   **The filter bar** can filter the list in order to help you find
    what you want. It will filter on the genes names **AND** the content
    of the [[*Documentation*\#Annotations|annotations]] if you have any.
-   **The ‘select all’ button** is used to select or deselect every gene
    of the current list
-   **The ‘show selection’ button** shows you the current list of genes
    you selected, so can deselect easily any of them.


Try to select some genes and some experiments of the list you made
previously. Then click on the “raw results” button.

p=. {{thumbnail(DOC\_Results.png, size=300, title=Example of raw
results)}}

You can see a display table containing the part of your dataset
corresponding to the genes and experiments you selected. Yeay.

This is the main way to select and retrieve data from Cassandre. You can
change your selection and click on the raw results button to refresh
instantly the table.

Now let’s talk about the results table.

### Results table

When you want to display just raw data, you get this table :

p=. {{thumbnail(DOC\_RawResultsExample.png, size=300, title=Example of
raw results)}}

There are few things you can do here :

-   **Order a column** by clicking on a header. The column will then be
    ordered numerically if it contains numbers and alphabetically if it
    contains words.
-   **Set the limit of rows displayed** by choosing a limit in the
    drop-down button made for that.
-   **Activate the filters** in order to filter accurately each column
    by entering some keywords.
-   **Reset the filters** properly when you’re done.
-   **Download the results** in TSV file. A drop-down button will allow
    you to choose how to fill (or not) the empty cells. Sometimes it can
    be useful to fill empty cells with something like “null” or “NA” if
    you plan to reuse this file programmatically, with R for example.
-   **Erase the table** to just remove the results from your screen.
    Only the table is erased, data are **NOT** deleted from Cassandre.

p=. {{thumbnail(DOC\_FilteredResults.png, size=300, title=Example of raw
results)}}

Annotations
-----------

Cassandre allows you to add annotations to your genes, which are
basically just another table (like Excel spreadsheet or TSV file) with
each line describing a gene. Of course, the first column must contain
the same names that were in the first column of your dataset, but not
necessarily all of them or in the same order.

### Add annotations

p=. {{thumbnail(DOC\_AnnotationsExample.png, size=300, title=Annotations
example)}}

To add a new set of annotations for your genes, go to Annotations tab. A
small form allows you to choose your file and does the usual actions:

p=. {{thumbnail(DOC\_AddAnnotations.png, size=300, title=Add
annotations)}}

-   **Send** will send the file to the Cassandre database if everything
    is OK. Otherwise, an error message may appear.
-   **Display** will display the content of the file, allowing you to
    check it if you want to. Note that this only displays the content in
    the browser, the file is **NOT** sent and stored. For more
    information about the display table, check this chapter:
    [[*Documentation*\#Results-table|Results table]]
-   **Reset** will erase the form properly.

Once the annotations are uploaded, you will see them in the gene list on
the side menu. Leave your cursor on a gene for a second to make it
appear. \
If a gene name correspond to a line in the annotations, it will be shown
in a little panel.

p=. {{thumbnail(DOC\_AnnotationsAdded.png, size=300, title=When there is
annotations for the genes)}}

### Delete Annotations

If you want to remove all the annotations from your database just click
on the delete button. A message will ask you to confirm before deleting
everything.

p=. {{thumbnail(DOC\_DeleteAnnotations.png, size=300, title=Deleting all
annotations)}}

Metadata
--------

Work in progress…
