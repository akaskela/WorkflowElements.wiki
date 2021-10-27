This activity gets several audit details for the record the workflow runs on, based on a configurable time span, and returns the details as an HTML table for an email or a CSV table for a task or other record.

The table generated from this activity includes the date and time the change was made (presented in a user-configured timezone), the user who made the change, the attribute name and the pre and post values for the field.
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
<td width="30%">Max # of audit logs (up to 100)</td>
<td width="15%">Whole Number</td>
<td width="40%">The maximum number of audit events to include (most recent first).</td>
<td width="15%">100</td>
</tr>
<tr>
<td width="30%">Time Zone for Display</td>
<td width="15%">Option Set</td>
<td width="40%">The timezone that the datetime should be displayed in. Can be a dynamic or one of the 75 static values supported by CRM:
- The User Running the Worklfow
- The Owner of the Record
- (GMT-10:00) Hawaii</td>
<td width="15%">The User Running the Workflow</td>
</tr>
<tr>
<td width="30%">Time Period Value</td>
<td width="15%">Whole Number</td>
<td width="40%">The number of the selected time period that you want to include in the search.</td>
<td width="15%"></td>
</tr>
<tr>
<td width="30%">Time Period Unit</td>
<td width="15%">Option Set</td>
<td width="40%">The units which you want to use to manipulate the date (Year, Month, Week, Day, Hour, Minute)</td>
<td width="15%"></td>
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
</tbody>
</table>
<h2>Output Parameters</h2>
<table style="height:434px;" width="678">
<tbody>
<tr>
<td width="30%">Parameter Name</td>
<td width="20%">Type</td>
<td width="50%">Description</td>
</tr>
<tr>
<td width="30%">Number of Fields in Audit Result</td>
<td width="20%">Whole Number</td>
<td width="50%">The number of fields in the audit detail.</td>
</tr>
<tr>
<td width="30%">Audit History (HTML)</td>
<td width="20%">Text</td>
<td width="50%">The audit record, formatted as HTML based on the default styles. This can be used for emails or other HTML enabled fields.</td>
</tr>
<tr>
<td width="30%">Audit History (CSV)</td>
<td width="20%">Text</td>
<td width="50%">The audit record with no special formatting. The cells are separated with a comma (,) and rows with a line break. This should be used when for non-HTML fields like Description on an activity or more other text fields.</td>
</tr>
</tbody>
</table>