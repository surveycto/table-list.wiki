The table-list field plug-in is designed to help make it easier to find and pick the right choices in multidimensional choice lists used with _[select_one](https://docs.surveycto.com/02-designing-forms/01-core-concepts/03h.field-types-select-one.html)_ and _[select_multiple](https://docs.surveycto.com/02-designing-forms/01-core-concepts/03i.field-types-select-multiple.html)_ fields. This field plug-in works with a list of choices that are supplied statically in a form design, or dynamically from [pre-loading data](https://docs.surveycto.com/02-designing-forms/03-advanced-topics/04.search-and-select.html). The field plug-in allows for sorting of columns and searching the list.

<h2>Why a table-list view</h2>


There are other ways to search and filter through choice lists in SurveyCTO, either using [choice filter expressions](https://docs.surveycto.com/02-designing-forms/03-advanced-topics/02.cascading-selects.html) or the [search() function](https://docs.surveycto.com/02-designing-forms/04-sample-forms/12.search-and-select.html), which can help to narrow the length of a choice list. However, filtering using these methods requires an additional field to capture a filter value per list attribute you wish to filter by. Also, the attributes that the list is filtered with using these methods are hidden on previous screens, which is less convenient if you need to make changes.

In contrast, the table-list view will allow you to present all attributes of each choice on one screen. Using the example of a household roster, you can provide information about the name, gender and age of each household member in a table, hence making it easier to select the correct member. In addition, the list can be sorted and filtered on the same screen, making it easier to find the youngest child, or the oldest man, for example.

<h2>How does it work?</h2>


The table-list view plugin works like a normal _select_one_ or _select_multiple _field, except that it requires specially formatted label values. That special formatting involves including a special character to use as a delimiter that separates each attribute in the label for the choices. 

The table-view field plug-in takes two parameters to build the table:



1. _Delimiter_: used to indicate where column breaks should appear.
2. _Headers_: a comma-separated list of table headers. 

Following the example earlier, a choice list prepared for use with the table-view field plug-in would look something like this: 


<table>
  <tr>
   <td><strong>list_name</strong>
   </td>
   <td><strong>value</strong>
   </td>
   <td><strong>label</strong>
   </td>
  </tr>
  <tr>
   <td>hhmember
   </td>
   <td>1
   </td>
   <td>Jane Doe|Female|27
   </td>
  </tr>
  <tr>
   <td>hhmember
   </td>
   <td>2
   </td>
   <td>John Doe|Male|45
   </td>
  </tr>
  <tr>
   <td>hhmember
   </td>
   <td>3
   </td>
   <td>Mary Doe|Female|20
   </td>
  </tr>
</table>


Notice in the _label_ column that the attributes are delimited by a "|" (or "pipe") character. The field plug-in is specified in the form design by using the following in the _appearance_ for a _select_one_ or _select_multiple_ field:

`custom-table-list(delimiter="|", headers="Name, Gender, Age")`

The delimiter option specifies the pipe character that was used in the _label_ column, which is where column breaks will appear. You can use any other character as a delimiter though. Together with the "headers", the following table is displayed:


<table>
  <tr>
   <td>Name
   </td>
   <td>Gender
   </td>
   <td>Age
   </td>
  </tr>
  <tr>
   <td>Jane Doe
   </td>
   <td>Female
   </td>
   <td>27
   </td>
  </tr>
  <tr>
   <td>John Doe
   </td>
   <td>Male
   </td>
   <td>45
   </td>
  </tr>
  <tr>
   <td>Mary Doe
   </td>
   <td>Female
   </td>
   <td>20
   </td>
  </tr>
</table>


<h2>Detailed Example:</h2>


_Download the [sample form here](https://github.com/surveycto/table-list/raw/master/extras/example_form/table-list%20sample%20folder.zip) and the [field plug-in file](https://github.com/surveycto/table-list/raw/master/table-list.fieldplugin.zip) here and upload to your server to test this out._

One of the most common workflows amongst SurveyCTO users involves collecting demographic information on household members. SurveyCTO provides a number of ways of doing this and even has workflows that allow for collecting information about household members and choosing from a list of those members. This is well [documented here](https://docs.surveycto.com/02-designing-forms/04-sample-forms/09.rosters-choosing-earlier-entries.html) so take some time to read through and understand how the roster information is being collected and stored. In this example we modify the second variation to give us a table-list of household members, displaying their names, genders and ages. 

We create a delimited label for each household member by passing the variables into the label column of the choices sheet and separating the different variables for each member with a pipe ('|'). 


<table>
  <tr>
   <td><strong>list_name</strong>
   </td>
   <td><strong>value</strong>
   </td>
   <td><strong>label</strong>
   </td>
  </tr>
  <tr>
   <td>hhmember
   </td>
   <td>1
   </td>
   <td>${fam_name1}|${fame_gender1}|${fam_age1}
   </td>
  </tr>
</table>


You can then have a _select_one_ field that uses this choice list and give it an _appearance_ that presents a table-list. This might look like this in a spreadsheet form design:


<table>
  <tr>
   <td><strong>type</strong>
   </td>
   <td><strong>name</strong>
   </td>
   <td><strong>label</strong>
   </td>
   <td><strong>appearance</strong>
   </td>
  </tr>
  <tr>
   <td>select_one hhmember
   </td>
   <td>worker_member
   </td>
   <td>Select the oldest household member present?
   </td>
   <td>custom-table-list (delimiter="|", headers="Name,Gender,Age")
   </td>
  </tr>
</table>


Once you have entered some data, you will get a view like this:

![Picture of table with sample data](https://github.com/surveycto/table-list/raw/master/extras/sample-table.PNG)


You can sort the table by age by clicking/tapping on the column header making it easy to select the youngest or oldest member. 

<h3>Other considerations</h3>


<h4>Pre-loaded choice lists</h4>


The same principles can be used for [pre-loaded choice lists](https://docs.surveycto.com/02-designing-forms/03-advanced-topics/04.search-and-select.html). The column being referenced in the pre-load CSV file, or dataset that contains the label, can have delimited text in it which will be rendered as a table in the same way.

The table-list field plug-in does not support the search() function's feature to specify multiple pre-load data columns for use in the label. Instead you can specify a number of table-view columns using a delimiter as above, stored in a single column of pre-load data.

<h4>Combining with pre-existing filter features</h4>


Other filtering features native to SurveyCTO like [choice filtering](https://docs.surveycto.com/02-designing-forms/03-advanced-topics/02.cascading-selects.html) and [pre-loading choice lists](https://docs.surveycto.com/02-designing-forms/03-advanced-topics/04.search-and-select.html) can be used with a _select_one_ or _select_multiple_ field with the table-list field plug-in. So, while you can filter the list using the field plug-in's options, you can also filter choice lists based on previously captured answers, which remains useful.

<h4>Labels for exported data</h4>


If you plan on exporting data in SPSS format or to view in Stata, it is worth considering how the labels for values will be generated as a consequence of using the table-list field plug-in. If a choice is labelled, "Jane Doe|Female|27", that's what will appear when viewing labelled data. References to values stored in fields (e.g. "${name1}") also display as they are, not behaving as they do inside a form. 

Thankfully, SurveyCTO's [support for multiple languages](https://docs.surveycto.com/02-designing-forms/02-additional-topics/07.translating.html) can help. Aside from allowing for forms that respondents and enumerators who speak different languages can understand, you could also include an additional label translation that contains the ideal labels for your data. In other words, while you may prefer labels in English, you might include an additional translation option, also with English labels that you want labelling your values - not intended for users of the form.

**Note: **While you can choose the language to use for labels when generating a Stata .do file, the SPSS .sav file you can generate will export in the default language only. However, it is possible to change the default language before exporting so that you can get ideally labelled data.
