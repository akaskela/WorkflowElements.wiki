This activity takes a datetime field and lets you add or subtract any amount of time from it. Out of the box CRM lets you set fields to a modified date but you can't use it in a workflow.

Usage Examples:
<ul>
	<li>You want to set a reminder to 60 days from now, 61 if it's a Sunday. You would use this activity to get a date of today + 60, check if it's a Sunday (using Date - Get Date Components) and if so, use this again to get modified date + 1.</li>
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
<td width="30%">Date to Modify</td>
<td width="15%">Date Time</td>
<td width="40%">The datetime that will be altered.</td>
<td width="15%"></td>
</tr>
<tr>
<td width="30%">Unit</td>
<td width="15%">Option Set</td>
<td width="40%">The units which you want to use to manipulate the date (Year, Month, Week, Day, Hour, Minute)</td>
<td width="15%"></td>
</tr>
<tr>
<td width="30%">Number</td>
<td width="15%">Whole Number</td>
<td width="40%">The number of units that you want to modify the date by. Use a negative value to subtract time.</td>
<td width="15%"></td>
</tr>
</tbody>
</table>
<h2>Output Parameters</h2>
<table>
<tbody>
<tr>
<td width="30%"><strong>Parameter Name</strong></td>
<td width="20%"><strong>Type</strong></td>
<td width="50%"><strong>Description</strong></td>
</tr>
<tr>
<td width="30%">Modified Date</td>
<td width="20%">Date Time</td>
<td width="50%">The original date altered by the number of units set on the input parameters.</td>
</tr>
</tbody>
</table>