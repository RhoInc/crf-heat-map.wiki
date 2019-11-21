## Functional Specifications

### Filter by Site
This drop-down allows the user to filter by site on contains all of the sites included within the data set. Selecting a site will only show the data associated with that site.

### Filter by Freeze Status
This drop-down allows the user to filter by freeze status. The current options are "All" (default) and "Not Ready to Freeze". Choosing a freeze status will only show subjects that are associated with that freeze status.

### Filter by Subject Status
This multi-select menu allows the user to filter by subject status. The current options are "All" (default), "Completed", "Enrolled", and "Screen Failure". Choosing a subject status will only show subjects that are associated with that subject status.
  
### Subsetting
System will allow users to subset the data using 3 pre-defined subset groupings. Each subset defaults to "All" and the subsets can be applied concurrently. The labels on these subsets are limited to 10 characters. 

### Display Cell Annotations
Users can select the checkbox to display the annotation for all cells. This annotation is a calculation of the percentage of completion for blue cells or the number of queries for green cells. Users can unselect the checkbox to remove the annotations in each cell.

### Expand All 
Users can select the checkbox to expand all of the rows nested inside the ID column. Users can unselect the checkbox to collapse the nesting and only show the high level ID data. 

### Show Status Subsetting
Users can select options from the drop-downs to create a heat map by site, subject, form, or field. The selection made in the first drop-down will be the high-level variable and the selections in the second and third drop-down will further subset the data; the chart will default to show the data by site, with the subjects nested beneath it.

### CRF Legend 
This legend indicates the percentage of completion for each form. the CRF legend uses blue shading, with light blue indicating less complete and the dark blue indicating more complete. 

### Queries Legend
This legend indicates the number of queries captured for each column. The Queries legend uses green shading to indicate query status, with light green indicating less complete and the dark green indicating more complete.

### Column Filter Sliders
Users have the ability to filter on a column between using an interactive slider. The filter will remove any records that do not fall within range for that column. Forms can be filtered to show data that falls between 0% and 100% and queries can be filtered to show data that falls between 0 and the max number of queries included in the data. Users can apply multiple column filters at a time. Users can reset the sliders to remove all of the column filters at once by selecting the "Reset sliders" button to the left of the slider controls. 

### Gridlines
The system will show small, white gridlines in between cells to separate them and make it easier for the user to differentiate between the column data.

### N/A
Cells with a denominator of 0 will "N/A" to indicate that the form is not applicable to that instance. These cells are shaded dark blue to indicate that they are complete and they are represented as 100% when the user filters on a column that includes an N/A cell.

### Hover
If the user opts to turn the cell annotations off, they can still view the annotations by hovering over the cells. If the user hovers over the following fields, they will see the percentage complete for each variable: CRF's Entered, Source Data Verified, Frozen, Signed, and Locked. If the user hovers over the Open Queries or Answered Queries cells, they will see the sum of queries for each cell

### Export Data
A data export button is located at the bottom of the page and includes the option to export the data as a CSV or XLSX. Exports will capture the current filtered data along with the raw data. The second tab within the export spreadsheet lists which filters the user has selected to produce the current export.
Regression Tests

**Filters and Options**

* Confirm that the default values for the Summarize by filter are Site, Subject ID, and None
* Confirm that the Summarize by filters display the data in the correct nesting format. For instance, if the first drop-down is set to Site and the second drop-down is set to Subject ID, then the ID column should initially display Site IDs and when you click on a row it will expand to show the Subject ID rows
* Confirm that the Site drop-down filter to the left of the heat map contains all of the sites included with the dataset
* Confirm that the default value for the Site drop-down is All
* Confirm that selecting a site filters the chart to show only the data associated with that site
* Confirm that these filters should be present by default: Subset 1, Subset 2, Subset 3, Subject Freeze Status, and Subject Status. If any are missing, a warning should be in the log that reads The [ filter variable ] filter has been removed because the variable has only one level
* Confirm that the default value for the Subject Freeze Status filter is All (If filter not present, confirm that a message error is in the log)
* Confirm that selecting Not Ready to Freeze shows only subjects associated with that status (If filter not present, confirm that a message error is in the log)
* Confirm that the Subject Status filter has the following options: Completed, Enrolled, Screen Failure
* Confirm that choosing a Subject Status filter will only show subjects that are associated with that status
* Confirm that the default is for all of the Subject Status filter options to be selected
* Confirm that the 3 Subset filters to the left of the heat map have an option for All
* Confirm that the 3 Subset filters default to All
* Confirm that each Subset filter changes the display appropriately so that only the selected subset data is displayed
* Select and de-select the checkbox for Display Cell Annotations to confirm that the percentages and queries appear and disappear in the cells (%'s = completion percentage for blue cells and queries = number of queries for green cells)
* Confirm that selecting the Expand All checkbox expands the ID column to show all of nested data
* Confirm that de-selecting the Expand All checkbox collapses all of the nested data and only the high level ID's are displayed
* Confirm that "Loading" text appears in the top left of the page when changing nesting or filters
* Confirm that the Subject Status filter is multi-selectable
* Confirm the three nesting controls appear above the chart
* Confirm the 3 Subset controls all have the same width
* Confirm the Webcharts controls appear to the left of the chart
* Confirm that a 'Ready for Freeze' column appears
* Confirm that a filter appears for 'Subject Freeze Status' and appropriately filters the data (If filter not present, confirm that a message error is in the log)
* Verify that the default nesting column names (the Summarize by selection options) appear as: Site, Subject ID, Folder, Form
* Verify you can change the default labels of nesting columns to custom labels
Set the Summarize by to Folder at the top level and verify that the folders are sorted numerically instead of alphabetically
* Confirm that when the Summarize by subset filters nest to 'subject ID' 'folder' 'form', that it doesn't take more than a few seconds.
Set the Summarize by nests to Subject ID, Folder, Form. Check 'Expand All' box and verify that a message appears warning the user that this action will draw a lot of rows and prompting them to confirm.
Set nesting_filters: true and verify that a section in the left column called "Nesting Filters" appears below the "Controls" section
Set nesting_filters: false and verify that the section in the left column called "Nesting Filters" does not appear below the "Controls" section
* Confirm the nesting options auto change (Example: Set the nests to Subj ID, Folder, Form. Then bump them up so Folder is on top, Form is second and then the third nest should auto set to None.)
* Confirm the "All" filter logic is working as expected (Download the CAT data, add an "All" value in the "Status" column and upload the updated file. Select the top "All" option from the Subject Status dropdown and verify that all chart data is displayed. Select the second "All" option and verify that only a subset is displayed.)
* Confirm all filters are centered in the left-side panel so they can span the whole panel and their labels appear above them instead of beside them.
* Confirm nest variables (site, subject, folder, form) appear in the controls section as drop-downs beneath the other controls and subset the data upon selection.

**Legends**

* Confirm the CRF legend appears at the top of the page. It has %'s that range from light blue to dark blue, with the darker the blue indicating the higher % of complete
* Confirm the Queries legend appears at the top of the page. It has the number of queries completed that range from light green to dark green with the darker green indicating the higher number of complete

**Chart: Column Sliders and Appearance**

* Confirm that an "Overall" bar appears at the top of the chart showing study averages as a top row for each column.
* Confirm that each column has input boxes that appear at the top of each column
* Confirm that Form columns have a range of 0% to 100% and Query columns have a range of 0 to the max number of queries within that dataset
* Confirm that when you click in an input box and start typing, the chart does not update as you move it, but it updates after you click out of the box.
* Confirm up and down arrows appear beside numbers in input boxes and that they can increase or decrease the value.
* Confirm that multiple column input boxes can be adjusted simultaneously
* Confirm that the Reset Ranges button removes the filters and returns each column filter to the default
* Change the "sliders" setting to True
* Confirm that when you click on a slider and drag it around on its range, the chart does not update as you move it, but it updates after you release the slider.
* Confirm that multiple column sliders can be adjusted simultaneously
* Confirm that the Reset Sliders button removes the filters and returns each column filter to the default
* Confirm that gridlines appear between cells
* Verify that N/A cells are labeled as such
* Verify that N/A cells are the same color as 100% columns (Dark blue)
* Confirm that when set a slider to a value that the parent does not match, but at least one child does, the parent remains visible and its children display below it when the nest is expanded. Verify that the parent row is shaded gray and that its percentage is still visible and shows in black text.
Drag a top slider below 100% and verify that it filters out N/A cells.
Set the column filter boxes to two numbers that are the same as values in that column and verify that both rows do not disappear. (e.g. using the default data set the filter for Entered to 39% - 76% and verify that the rows with 76% and 39% both stay
Download the CAT data (use the csv export on the Preview page, not the export on the main page), add a lengthy value in the sitename column like "wow, this is really lengthy-I'm kind of shocked at how lengthy this has gotten", and upload the updated file. Verify that this ID value in the heatmap does not wrap, gets cut off, and that you can see the full text by hovering over it
* Confirm that setting the top level nesting variable to "Form" sets the form at the top to "DM"
* Confirm that removing the form_ordinal setting and verify that forms display alphabetically instead
* Verify that info bubbles no longer appear next to column headers and that hovering over these headers causes a question mark cursor and the details about the column to appear
Change the second nesting dropdown to "None" and verify that the third dropdown is disabled and you are unable to change it
* Confirm that setting all values of a filter variable equal to the same value and rendering the chart will cause the filter to not show up, and a note should print to the console that it was removed (
Download the data file.
Delete all values in any of these columns: status, subjfreezeflg, sitename, subset1, subset2, subset3.
Upload the edited data file and re-render the chart.
The filter representing the edited column should not appear.)
* Confirm that removing the following settings doesn't effect the charts ability to render appropriately (visit_order_col,
    status filter_col (you'll remove the whole object so delete :
    {
    value_col: 'status',
    label: 'Subject Status',
    subject_export: true
    }
    subjfreezeflg filter_col (remove whole object just like above)
    )
* Verify that fractions appear next to all percentages when the 'Display Fractions' control is checked and disappear when it is unchecked
* Click an id and verify that it's children rows that appear also have fractions
* Check a fraction and verify that it equals the percentage it's paired with (it'll round down to the percentage)

**Hover**

* Confirm that when cell annotations are turned off, hovering over the cells in following fields will still have the % data appear: CRF's Entered, Source Data Verified, Ready for Freeze, Frozen, Signed, and Locked
* Confirm that when cell annotations are turned off, hovering over the cells in following fields will still have the query sums data appear: Open Queries, Answered Queries

**Exports**

* Confirm that data export buttons appear at the bottom of the page, CSV and XLSX
* Confirm that each option is able to produce an export of the current data opened in excel
* Confirm that if using the XLSX export option, a second tab appears which lists the filter options that were selected to produce the current data export
* Confirm that if a subject is a nest variable that subject-level characteristics like 'Subject Status' appear in the output of an export
* Confirm that if a subject is not a nest variable then subject-level characteristics like 'Subject Status' do not appear in the output of an export
* Confirm that when clicking on one of the export buttons, the output does not contain total rows for the nesting columns
* Verify that a csv export contains information on the currently applied filters
* Verify that an xlsx export contains information on the currently applied filters in the second tab but does not in the first tab
* Verify that subject status, freeze status, and site appear in the export when subject is a nest level
* Download the xslx export and verify that its colors and values in excel match those on the renderer
* Verify that a 'Report' button appears beside the regular export buttons
* Confirm that you can download the report by clicking the button
* Verify that the downloaded xlsx contains four tabs - one for each nesting variable
* Set the renderer to have the nesting : Forms. Then verify that the values, colors, and order of rows in the Forms tab of the automated report match the newly rendered renderer
* Download csv output and verify that the values under the Filter column match the names of the filters in the renderer (e.g. Site, Folder, Subset 1) not be the raw column names (e.g. sitename, foldername, subset1). Repeat for the 'Current Filters' tab in xlsx output.
* Verify that when you open the Report export, 'folderinstancename' does not appear but instead the column header is 'Folder'.
* Verify that when you open the xlsx export, 'sitename' does not appear but instead the column header is 'Site'.
* Verify that when you open the xlsx export, 'subjectnameoridentifier' does not appear but instead the column header is 'Subject ID'.
* Verify that when you open the Report export, 'ecrfpagename' does not appear but instead the column header is 'Form'
* Confirm that when clicking on the report button, the export xlxs subject-level columns (site, subject status & subject freeze status) are not blank where their headers appear
* The columns (site, subject status & subject freeze status) should only appear if there's a subject column (e.g. the first tab of the report shouldn't have them, but the other three should)
* When clicking the "Report" button, verify that the Folder tab of the report has site and subject nest columns
* When clicking the "Report" button, verify that the Form tab of the report has site, subject, and folder nest columns.
* Change some of the filter values on the renderer. Click the "Report" button and verify that a filters tab appears in the report that matches the currently selected filters

**Miscellaneous**

* Confirm crfHeatMap.js appears in the top-level of the repo rather than in the build folder.
* Confirm the following destroy method works (It'll be easier to follow the directions here: #135 as there are also visuals in case there is something confusing about the muli-part test)

Regression tests filter options may vary by dataset. This test is based on the dataset dataCleaning/rx_DataPage.csv