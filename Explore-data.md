Once you have uploaded your first sets, time to explore it.

### Search columns

The tab “Search columns” will show you a single search bar that do everything. Start to type a column name and a list of columns matching what you are typing will appear.

[[images/SearchColumns.png|alt=The columns tab]]

The list you obtain this way, is actually the headers of the dataset you just uploaded, filtered by the criteria you entered in the search bar. You can enter either a column name, a dataset name, or a metadata value.

The name on the left is the column name, and on the right you have a list of datasets names where this column appear. If you leave your cursor on a column name, you will able to see the metadata of this column if there is any.

The important thing to understand here is that only the columns of the datasets you selected in the Datasets section will be searched and possibly shown. This is designed to not overwhelm you with columns of datasets you are not interested in so you can easily access to what you want.

If you want to select or deselect a dataset, go to the Datasets section and click on the checkboxes at the start of each row.

Once the selection you made interests you, press enter or click on the select button to store the list of columns on the side menu. The name of the list will be the criteria you entered in the search bar. If you click on it, you will retrieve the columns you selected.

[[images/ColumnListSelected.png|alt=When a list of columns is selected]]

As you can see, you actually select **groups of columns** with this research. This is designed to allow you to create “thematic” groups of interests. This way, you can easily and quickly switch, select, or deselect columns when you want to explore your data, display results or create some graphs.

Of course you can create many lists of columns even if one of them appears more than one time.

**Concerning the lists :**

-   **The blue badge** indicates the total number of elements in this list.
-   **The green badge** indicates the number of selected elements in the list.
-   **The cross** allow you to remove the list.
-   **The metadata** of a column can be seen by leaving your cursor on the name.

Try to select some columns of the list you made previously. Then click on the “raw results” button.

[[images/Results.png|alt=Example of raw results]]

You can see a display table containing the part of your dataset corresponding to the columns you selected.

This is the main way to select and retrieve data from Cassandre. You can change your selection and click on the raw results button again to refresh the table.

### Search rows

You can select **groups of rows** the same way. Go to the "Search rows" tab and enter one or several criteria. It can be row IDs, datasets name or metadata values.

[[images/SearchRows.png|alt=The rows tab]]

As you can see the display is a bit different than the columns list. You have three main informations in this table :

-   **ID** is the row identifier.
-   **Datasets** shows the number of datasets in which this row ID appear. You can get the list of datasets by putting your cursor on the number.
-   **Metadata** contains all the metadata for this row ID if there is any. To know how to upload metadata for your rows, see the [Rows metadata section](https://github.com/C3BI-pasteur-fr/Cassandre/wiki/rows-metadata).

Once the selection you made interests you, press enter or click on the select button to store the list of rows on the side menu. The name of the list will be the criteria you entered in the search bar. If you click on it, you will retrieve the rows you selected.

Just as the column lists there is some additional informations :

-   **The blue badge** indicates the total number of elements in this list.
-   **The green badge** indicates the number of selected elements in the list.
-   **The cross** allow you to remove the list.
-   **The datasets and metadata** of a row can be seen by leaving your cursor on the name.
-   **The options button** besides the main "rows" title (with three little lines) allows you to add a label to each row ID in the lists. A label can be either the dataset list in which the row appears or any metadata field (for instance a gene name, ORF..) if there is metadata. This is designed to help you to recognize more easily your rows if the ID is not enough explicit. Once you selected a label, the corresponding information will appear in the lists. If there is no information for a row it's maybe that it doesn't exists (a row with no metadata for example).

If you select some rows of the list you made previously and then click on the "raw results" button, you will get only the rows of the dataset corresponding to your selection. This works exactly like the columns selection, as seen previously.

[[images/AddRowsLabel.png|alt=When you add a label for the rows lists]]

Now let’s talk about the results table.

### Results table

When you want to display just raw data, you get this table :

[[images/RawResultsExample.png|alt=Example of raw results]]

There are few things you can do here :

-   **Order a column** by clicking on a header. The column will then be ordered numerically if it contains numbers and alphabetically if it contains words.
-   **Set the limit of rows displayed** by choosing a limit in the drop-down button made for that.
-   **Activate the filters** in order to filter accurately each column by entering some keywords.
-   **Reset the filters** properly when you’re done.
-   **Download the results** in as a TSV file. A drop-down button will allow you to choose how to fill (or not) the empty cells. Sometimes it can be useful to fill empty cells with something like “null” or “NA” if you plan to reuse this file programmatically, with R for example.
-   **Erase the table** to just remove the results from your screen. Only the table is erased, data are **NOT** deleted from Cassandre.

[[images/FilteredResults.png|alt=Example of filtered results]]


### Visualisation

Work in progress...