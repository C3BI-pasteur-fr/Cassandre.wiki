The first thing to do when you start Cassandre is to fill it with data. The “Datasets” tab will lead you to the section designed to manage everything about (spoiler alert) datasets. If you are using Cassandre for the first time, the page may indicates there is no data in it.

[[images/DatasetsPage.png|alt=The Datasets tab]]

### Add a new dataset

To add a new set of data, click on the “Add a new set” button. The little form allows you to add a file in different formats as displayed beneath the browse button. Then you can modify the name of this set and add a description to help you remember what it is later. Here we choose to upload a TSV file called rpl.txt, rename it in just rpl and add a short description.

[[images/AddDataset.png|alt=The form to add a new dataset]]

Then you have three buttons to handle your file:

-   **Preview** will display the content of the file, allowing you to check it if you want to. Note that this only displays the content in the browser, the file is **NOT** sent and stored. For more information about the display table, see [the section about the results table.](https://github.com/C3BI-pasteur-fr/Cassandre/wiki/explore-data#results-table)
-   **Upload** will send the file to the Cassandre database if everything is OK. Otherwise, an error message may appear.
-   **Reset** will erase the form properly.

You can also add metadata for the columns of this dataset. Be sure that the first column of this metadata file contains the same names than the headers of your dataset. Keep in mind that this is optional.

After sending the file, if everything went well, a success message will appear and the dataset will be shown in the list above.

### Manage the datasets list

The “Datasets” list allows you to do everything you need with your datasets.

[[images/DatasetUploaded.png|alt=When a new dataset is uploaded]]

Let’s make a list of all the buttons, fields and components you can interact with in order to manipulate your datasets the way you want:

-   **The Show all button** shows all the datasets that have been previously hidden and the buttons to do or undo it. This is useful to lighten the list when you are no longer interested in a dataset but don’t want to remove it completely.
-   **The filter bar** allows you to filter the list by entering a dataset name or posted date, even incomplete, in order to reduce the list when there is too many sets.
-   **The check boxes** are used to select a dataset to explore it later in the search sections. Unchecked datasets will be ignored when searching for data. This way you can decide which data you’re interested into without hiding or removing a dataset completely. You can click on the entire line to select a set, not only on the check box. For further information about the role of this selection, see [the section about the columns search.](https://github.com/C3BI-pasteur-fr/Cassandre/wiki/explore-data#search-columns)
-   **Name** correspond to the name of the dataset.
-   **The description** you provided before the upload can be seen if you leave your cursor on the dataset line for a second.
-   **Posted date** is the date of insertion of this dataset into Cassandre. This is generated automatically and cannot be changed.
-   **The columns button** will display the list of headers in this dataset with their metadata if there is any.
-   **The rows button** will display the list of rows IDs in this dataset and their corresponding metadata if there is any.
-   **The data button** will display the entire dataset.
-   **The edit button** opens a little form to easily modify your dataset name and description.
-   **The remove button** will delete a dataset from Cassandre. A message will ask you to confirm before deleting everything. This is not recoverable so be sure of what you do.

### Database information

This panel shows you some statistics about your datasets such as the number of sets and the total number of different rows and columns in those sets. It also indicates how much of sets, rows and columns are currently selected based on what is checked in the datasets list.

[[images/StatsPanel.png|alt=The statistics information panel]]

