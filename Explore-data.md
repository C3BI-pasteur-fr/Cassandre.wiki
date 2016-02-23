Once you have uploaded your first sets, time to explore it.

### Search experiments

The tab “Search experiments” will show you a single search bar that do everything. Start to type an experiment name and a list of experiment matching what you are typing will appear.

[[images/SearchExperiments.png|alt=The experiments tab]]

The list you obtain this way, is actually the experiments (the headers) of the dataset you just uploaded, filtered by the criteria you entered in the search bar. Only the experiments names matching the word or letters you entered will be displayed.

The important thing to understand here is that only the experiments of the datasets you selected in the Datasets section will be searched and possibly shown. This is designed to not overwhelm you with experiments of datasets you are not interested in so you can easily access to what you want.

Once the selection you made interests you, click on the select button to store the list of experiments of the side menu. The name of the list will be the criteria you entered in the search bar. If you click on it, you will retrieve the experiments you selected.

[[images/ExpListSelected.png|alt=When a list of experiments is selected]]

As you can see, you actually select **groups of experiments** with this research. This is designed to allow you to create “thematic” groups of interests. This way, you can easily and quickly switch, select, or deselect experiments when you want to explore your data, display results or create some graphs.

Of course you can create many lists of experiments even if one of them appears more than one time.

**Concerning the lists :**

-   **The blue badge** indicates the total number of elements in this list.
-   **The green badge** indicates the number of selected elements in the list.
-   **The cross** allow you to remove the list.

Try to select some genes and some experiments of the list you made previously. Then click on the “raw results” button.

[[images/Results.png|alt=Example of raw results]]

You can see a display table containing the part of your dataset corresponding to the genes and experiments you selected. Yeay.

This is the main way to select and retrieve data from Cassandre. You can change your selection and click on the raw results button to refresh instantly the table.

Now let’s talk about the results table.

### Results table

When you want to display just raw data, you get this table :

[[images/RawResultsExample.png|alt=Example of raw results]]

There are few things you can do here :

-   **Order a column** by clicking on a header. The column will then be ordered numerically if it contains numbers and alphabetically if it contains words.
-   **Set the limit of rows displayed** by choosing a limit in the drop-down button made for that.
-   **Activate the filters** in order to filter accurately each column by entering some keywords.
-   **Reset the filters** properly when you’re done.
-   **Download the results** in TSV file. A drop-down button will allow you to choose how to fill (or not) the empty cells. Sometimes it can be useful to fill empty cells with something like “null” or “NA” if you plan to reuse this file programmatically, with R for example.
-   **Erase the table** to just remove the results from your screen. Only the table is erased, data are **NOT** deleted from Cassandre.

[[images/FilteredResults.png|alt=Example of filtered results]]
