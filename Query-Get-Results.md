This activity allows you to query Dynamics 365 for a data set and get the results back in a number of formats. You'll always get the results formatted as an HTML table to insert in an email or a CSV suitable for descriptions of tasks or other non-html fields.

You will also get back a text parameter containing a list of the first column of results (say, you want to get a list of order IDs for a customer).

Finally, if you're looking for a scalar query and you're concerned about the first row, first column, there are type-specific return parameters for that value. This is perfect for Fetch queries where you're running aggregation queries on the data and want to do a Check condition with the result.

 

The query can either bring back all records that match a query, or you can limit it to records related to whatever the workflow is running on (check out <a href="https://kaskela.wordpress.com/how-to-limit-query-result-to-related-records/">'How to: Limit query result to related records'</a> for more details).

Usage Examples:
<ul>
	<li>When a customer pays an invoice, get a table of their products to include in a receipt.</li>
	<li>When a customer opens a case, if they have spent more than $10,000 in the last 6 months, route it to a VIP queue.</li>
</ul>
<h2>Input Parameters</h2>
<table>
<tbody>
<tr>
<td width="30%"><strong>Parameter Name</strong></td>
<td width="15%"><strong>Type</strong></td>
<td width="40%"><strong>Description</strong></td>
<td width="15%"><strong>Default</strong></td>
</tr>
<tr>
<td width="30%">Pick a System View to Use</td>
<td width="15%">Saved Query record</td>
<td width="40%">A CRM view which was created as a system view. These are typically included with CRM out of the box or in other solutions.</td>
<td width="15%">{null}</td>
</tr>
<tr>
<td width="30%">or pick a Personal View to Use</td>
<td width="15%">User Query record</td>
<td width="40%">A CRM view which was created as a personal view.</td>
<td width="15%">{null}</td>
</tr>
<tr>
<td width="30%">or enter FetchXML to Use</td>
<td width="15%">Text</td>
<td width="40%">A CRM query represented by FetchXML. If you copy and paste it from CRM, make sure to remove all the line breaks before you paste it in or CRM may cut off the text and the query won't be valie.</td>
<td width="15%">{null}</td>
</tr>
<tr>
<td width="30%">Include Header for Table?</td>
<td width="15%">Boolean</td>
<td width="40%">Indicates if the Header row should be rendered. Header column names are based off the query results.</td>
<td width="15%">True</td>
</tr>
<tr>
<td width="30%">Table - Border Color</td>
<td width="15%">Text</td>
<td width="40%">The color of the grid lines.</td>
<td width="15%">#000000 (Black)</td>
</tr>
<tr>
<td width="30%">Header - Background Color</td>
<td width="15%">Text</td>
<td width="40%">The background color for the header.</td>
<td width="15%">#6495ED (Cornflower Blue)</td>
</tr>
<tr>
<td width="30%">Header - Font Color</td>
<td width="15%">Text</td>
<td width="40%">The font color of text in the header.</td>
<td width="15%">#FFFFFF (White)</td>
</tr>
<tr>
<td width="30%">Header - Make Font Bold</td>
<td width="15%">Boolean</td>
<td width="40%">Indicated if the header text should be bolded</td>
<td width="15%">True</td>
</tr>
<tr>
<td width="30%">Row - Background Color</td>
<td width="15%">Text</td>
<td width="40%">The background color of data rows 1, 3, 5...</td>
<td width="15%">#FFFFFF (White)</td>
</tr>
<tr>
<td width="30%">Row - Font Color</td>
<td width="15%">Text</td>
<td width="40%">The font color of data rows 1, 3, 5...</td>
<td width="15%">#000000 (Black)</td>
</tr>
<tr>
<td width="30%">Alternating Row - Background Color</td>
<td width="15%">Text</td>
<td width="40%">The background color of data rows 2, 4, 6...</td>
<td width="15%">#F0F8FF (Alice Blue)</td>
</tr>
<tr>
<td width="30%">Alternating Row - Font Color</td>
<td width="15%">Text</td>
<td width="40%">The font color of data rows 2, 4, 6...</td>
<td width="15%">#000000 (Black)</td>
</tr>
<tr>
<td width="30%">List - Item separator</td>
<td width="15%">Text</td>
<td width="40%">The separator to use building the list</td>
<td width="15%">Comma and a space: '. '</td>
</tr>
<tr>
<td width="30%">List - Include Empty Items</td>
<td width="15%">Boolean</td>
<td width="40%">If a list should include empty items</td>
<td width="15%">False</td>
</tr>
</tbody>
</table>
<h2>Output Parameters</h2>
<table style="height:434px;" width="678">
<tbody>
<tr>
<td width="30%"><strong>Parameter Name</strong></td>
<td width="20%"><strong>Type</strong></td>
<td width="50%"><strong>Description</strong></td>
</tr>
<tr>
<td width="30%"># of Results</td>
<td width="20%">Whole Number</td>
<td width="50%">The number of rows returned when the query is executed.</td>
</tr>
<tr>
<td width="30%">Table - Query Results (HTML)</td>
<td width="20%">Text</td>
<td width="50%">The table results, formatted as HTML based on the default styles. This can be used for emails or other HTML enabled fields.</td>
</tr>
<tr>
<td width="30%">Table - Query Results (CSV)</td>
<td width="20%">Text</td>
<td width="50%">The table results with no special formatting. The cells are separated with a comma (,) and rows with a line break. This should be used when for non-HTML fields like Description on an activity or more other text fields.</td>
</tr>
<tr>
<td width="30%">List - Query Results as a List</td>
<td width="20%">Text</td>
<td width="50%">The first column of results, separated with a comma or other specified separator.</td>
</tr>
<tr>
<td width="30%">Single Value - Result as Whole Number</td>
<td width="20%">Whole Number</td>
<td width="50%">First row, first column of the result set, if the value can be parsed as a whole number</td>
</tr>
<tr>
<td width="30%">Single Value - Result as DateTime</td>
<td width="20%">Date Time</td>
<td width="50%">First row, first column of the result set, if the value is a date time.</td>
</tr>
<tr>
<td width="30%">Single Value - Result as Decimal</td>
<td width="20%">Decimal</td>
<td width="50%">First row, first column of the result set, if the value can be parsed as a decimal.</td>
</tr>
<tr>
<td width="30%">Single Value - Result as Double</td>
<td width="20%">Double</td>
<td width="50%">First row, first column of the result set, if the value can be parsed as a double.</td>
</tr>
<tr>
<td width="30%">Single Value - Result as Money</td>
<td width="20%">Money</td>
<td width="50%">First row, first column of the result set, if the value can be parsed as a decimal (then cast as a Money).</td>
</tr>
<tr>
<td width="30%">Single Value - Result as ID</td>
<td width="20%">Text</td>
<td width="50%">First row, first column of the result set, if the value can be parsed as a Guid. This is the text value of the ID since Guid is not a valid return type.</td>
</tr>
<tr>
<td width="30%">Single Value - Result as Text</td>
<td width="20%">Text</td>
<td width="50%">The text value of the first row, first column of the result set.</td>
</tr>
</tbody>
</table>