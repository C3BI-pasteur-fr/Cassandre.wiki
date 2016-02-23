Cassandre allows you to add annotations to your genes, which are basically just another table (like Excel spreadsheet or TSV file) with each line describing a gene. Of course, the first column must contain the same names that were in the first column of your dataset, but not necessarily all of them or in the same order.

### Add annotations

[[images/AnnotationsExample.png|alt=Example of an annotation spreadsheet]]

To add a new set of annotations for your genes, go to Annotations tab. A small form allows you to choose your file and does the usual actions:

[[images/AddAnnotations.png|alt=The annotations tab]]

-   **Preview** will display the content of the file, allowing you to check it if you want to. Note that this only displays the content in the browser, the file is **NOT** sent and stored. For more information about the display table, see [the section about the results table.](#results-table)
-   **Upload** will send the file to the Cassandre database if everything is OK. Otherwise, an error message may appear.
-   **Reset** will erase the form properly.

Once the annotations are uploaded, you will see them in the gene list on the side menu. Leave your cursor on a gene for a second to make it appear.
If a gene name correspond to a line in the annotations, it will be shown in a little panel.

[[images/AnnotationsAdded.png|alt=When there is annotations for the genes]]

### Delete Annotations

If you want to remove all the annotations from your database just click on the delete button. A message will ask you to confirm before deleting everything.

[[images/DeleteAnnotations.png|alt=When annotations are deleted]]
