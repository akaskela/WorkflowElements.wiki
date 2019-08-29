This activity allows you to retrieve a single value (string, decimal, whole number, guid etc. using [JsonPath query notation](https://www.newtonsoft.com/json/help/html/QueryJsonSelectToken.htm).

Examples:
<ul>
	<li>Retrieve an email address from the response to an API call.</li>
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
<td width="30%">Json String</td>
<td width="15%">Text</td>
<td width="40%">The Json string value to search.</td>
<td width="15%">{null}</td>
</tr>
<tr>
<td width="30%">Json Path</td>
<td width="15%">Text</td>
<td width="40%">The JsonPath query string to get the value.</td>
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
<td width="30%">Single Value - Result as Whole Number</td>
<td width="20%">Whole Number</td>
<td width="50%">The result of the JsonPath query, if the value can be parsed as a whole number</td>
</tr>
<tr>
<td width="30%">Single Value - Result as DateTime</td>
<td width="20%">Date Time</td>
<td width="50%">The result of the JsonPath query, if the value is a date time.</td>
</tr>
<tr>
<td width="30%">Single Value - Result as Decimal</td>
<td width="20%">Decimal</td>
<td width="50%">The result of the JsonPath query, if the value can be parsed as a decimal.</td>
</tr>
<tr>
<td width="30%">Single Value - Result as Double</td>
<td width="20%">Double</td>
<td width="50%">The result of the JsonPath query, if the value can be parsed as a double.</td>
</tr>
<tr>
<td width="30%">Single Value - Result as Money</td>
<td width="20%">Money</td>
<td width="50%">The result of the JsonPath query, if the value can be parsed as a decimal (then cast as a Money).</td>
</tr>
<tr>
<td width="30%">Single Value - Result as Text</td>
<td width="20%">Text</td>
<td width="50%">The result of the JsonPath query, first column of the result set.</td>
</tr>
</tbody>
</table>