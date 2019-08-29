This activity takes the components of a Date Time field and builds a Date Time value, which can be set on other records or used in comparisons to other Date Time fields in CRM.

Usage Examples:
<ul>
	<li>You want to set a date to 3/1 of the current year, but don't want to have to update the workflows every New Year. Use Date - Get Date Components to get the current year, then build a date by passing that into this activity.</li>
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
<td width="30%">Day of Month</td>
<td width="15%">Whole Number</td>
<td width="40%">The day of the month you want specified (1 - 31)</td>
<td width="15%"></td>
</tr>
<tr>
<td width="30%">Month (Option Set)</td>
<td width="15%">Option Set</td>
<td width="40%">The month of the year, in an Option Set.This is required, but if a numeric month is specified that takes precedence.</td>
<td width="15%">January</td>
</tr>
<tr>
<td width="30%">Month of Year (1 - 12)</td>
<td width="15%">Whole Number</td>
<td width="40%">The month of the year, as a whole number. Takes precedence over "Month (Option Set)"</td>
<td width="15%"></td>
</tr>
<tr>
<td width="30%">Year</td>
<td width="15%">Whole Number</td>
<td width="40%">The month of the year, in an Option Set.This is required, but if a numeric month is specified that takes precedence.</td>
<td width="15%"></td>
</tr>
<tr>
<td width="30%">Hour of the Day (0-23)</td>
<td width="15%">Whole Number</td>
<td width="40%">The hour to use in the date, from 0 - 23.</td>
<td width="15%"></td>
</tr>
<tr>
<td width="30%">Minute</td>
<td width="15%">Whole Number</td>
<td width="40%">The minute to use in the date, from 0 - 59.</td>
<td width="15%"></td>
</tr>
<tr>
<td width="30%">Time Zone to Use</td>
<td width="15%">Option Set</td>
<td width="40%">The timezone the input date is in. Can be a dynamic or one of the 75 static values supported by CRM:
- The User Running the Worklfow
- The Owner of the Record
- (GMT-10:00) Hawaii</td>
<td width="15%">The User Running the Worklfow</td>
</tr>
</tbody>
</table>
<h2>Output Parameters</h2>
<table>
<tbody>
<tr>
<td width="30%">Parameter Name</td>
<td width="20%">Type</td>
<td width="50%">Description</td>
</tr>
<tr>
<td width="30%">Date</td>
<td width="20%">Date Time</td>
<td width="50%">The date that was built based on the input values.</td>
</tr>
</tbody>
</table>