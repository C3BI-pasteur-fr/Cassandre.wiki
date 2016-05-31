Cassandre allows you to add metadata to your rows, which are basically just another table (like Excel spreadsheet or TSV file) with each line describing a gene. Of course, the first column must contain the same names that were in the first column of your dataset, but not necessarily all of them or in the same order.

[[images/RowsMetadataExample.png|alt=Example of a metadata spreadsheet]]

To add a new set of metadata for your rows, go to the metadata tab. A small form allows you to choose your file and does the usual actions:

[[images/AddRowsMetadata.png|alt=The metadata tab]]

-   **Preview** will display the content of the file, allowing you to check it if you want to. Note that this only displays the content in the browser, the file is **NOT** sent and stored. For more information about the display table, see [the section about the results table.](https://github.com/C3BI-pasteur-fr/Cassandre/wiki/explore-data#results-table)
-   **Upload** will send the file to the Cassandre database if everything is OK. Otherwise, an error message may appear.
-   **Reset** will erase the form properly.
-   **Show metadata** will display all the rows metadata found in the database.
-   **Delete metadata** will remove all the rows metadata from the database. A message will ask you to confirm before deleting everything.

When you upload a metadata file, it will automatically add or **update** informations about the rows. That means you can add several files or even upload an updated version of an old file.

[[images/RowsMetadataAdded.png|alt=When there is metadata for the rows]]
