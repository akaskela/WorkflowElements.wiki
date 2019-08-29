This activity will take a query, with the first column a numeric field, and return numerical analysis of the data set. All numeric types will work, including whole number, decimal, double, float or Money.

Given a query, Analyze Data Set will return the Mean, Median, Max and Min values, and the Standard Deviation (if there's more than one value).

If you specify Significant Digits and Decimal Places, decimal places will be evaluated first.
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
<td width="30%">Number of Significant Digits</td>
<td width="15%">Option Set</td>
<td width="40%">For all returned values, the number of significant digits to be included.</td>
<td width="15%">{not specified}</td>
</tr>
<tr>
<td width="30%">Number of Decimal Places</td>
<td width="15%">Option Set</td>
<td width="40%">For all returned values, the number of decimal places to be included.</td>
<td width="15%">{not specified}</td>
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
<td width="30%">Mean</td>
<td width="20%">Decimal</td>
<td width="50%">The mathmatic average of the set of numbers.</td>
</tr>
<tr>
<td width="30%">Median</td>
<td width="20%">Decimal</td>
<td width="50%">The number in the midpoint of the data set. If there's an even number of data points, it's between the two most center items.</td>
</tr>
<tr>
<td width="30%">Highest Number</td>
<td width="20%">Decimal</td>
<td width="50%">The largest number in the series</td>
</tr>
<tr>
<td width="30%">Lowest Number</td>
<td width="20%">Decimal</td>
<td width="50%">The lowest number in the series</td>
</tr>
<tr>
<td width="30%">Standard Deviation</td>
<td width="20%">Decimal</td>
<td width="50%">The standard deviation of the items in the data set, if n > 1.</td>
</tr>
<tr>
<td width="30%">Number of items in Data Set</td>
<td width="20%">Whole Number</td>
<td width="50%">Returns the number of items in the data set. This includes values of 0 but not null values.</td>
</tr>
</tbody>
</table>