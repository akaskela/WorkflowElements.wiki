This workflow activity gives you properties of a datetime that you can't get from CRM, things like the day of the week, or the month of the year.

Usage Examples:
<ul>
	<li>You want to set a reminder for today + 15 days, but if it's a Sunday then add an extra day</li>
	<li>Easily compare date parts in Check conditions (if date part month equals November...)</li>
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
<td width="30%">Date to Evaluate</td>
<td width="15%">Date Time</td>
<td width="40%">The datetime that you want metadata of.</td>
<td width="15%">{null}</td>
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
<td width="30%">Day of Week (Option Set)</td>
<td width="20%">Option Set</td>
<td width="50%">The day of the week as an Option Set; best used in Check conditions. Sunday - Saturday</td>
</tr>
<tr>
<td width="30%">Day of Week (Name)</td>
<td width="20%">Text</td>
<td width="50%">The day of the week as text; best used for displaying the day.</td>
</tr>
<tr>
<td width="30%">Day of Month</td>
<td width="20%">Whole Number</td>
<td width="50%">The day of the month, from 1 - 31</td>
</tr>
<tr>
<td width="30%">Day of Year</td>
<td width="20%">Whole Number</td>
<td width="50%">The day of the year, from 1 - 366. This is useful if you need to know the ordinal/Julian date for government work.</td>
</tr>
<tr>
<td width="30%">Month of Year (1 - 12)</td>
<td width="20%">Whole Number</td>
<td width="50%">The number of the month</td>
</tr>
<tr>
<td width="30%">Month of Year (Option Set)</td>
<td width="20%">Option Set</td>
<td width="50%">The month of year as an Option Set; best used in Check conditions. January - December</td>
</tr>
<tr>
<td width="30%">Month of Year (Name)</td>
<td width="20%">Text</td>
<td width="50%">The month of year as text; best used for displaying the month.</td>
</tr>
<tr>
<td width="30%">Year</td>
<td width="20%">Whole Number</td>
<td width="50%">A number representing the year part of the date.</td>
</tr>
<tr>
<td width="30%">Hour of the Day (0 - 23)</td>
<td width="20%">Whole Number</td>
<td width="50%">A number representing the hour part of the date.</td>
</tr>
<tr>
<td width="30%">Minute</td>
<td width="20%">Whole Number</td>
<td width="50%">A number representing the minute part of the date.</td>
</tr>
</tbody>
</table>