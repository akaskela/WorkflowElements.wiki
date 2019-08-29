This activity allows you to call out to a REST API from your workflow either synchronously or asynchronously and supply the required Headers and Body depending on the type of call you are making (e.g. GET, POST, PUT, PATCH)

Examples:
<ul>
	<li>Retrieve the manager’s email from Office 365 for a user who creates or is assigned a record and set the manager’s email on the record.</li>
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
<td width="30%">RequestHeaders</td>
<td width="15%">Text</td>
<td width="40%">A semicolon delimited string of name / value pairs. Example: Content-Type:application/json;Authentication:authtoken</td>
<td width="15%">{null}</td>
</tr>
<tr>
<td width="30%">Request Url</td>
<td width="15%">Text</td>
<td width="40%">The URL of the API you are calling.</td>
<td width="15%">{null}</td>
</tr>
<tr>
<td width="30%">Request Body</td>
<td width="15%">Text</td>
<td width="40%">The text representation of the body of the request.</td>
<td width="15%">{null}</td>
</tr>
<tr>
<td width="30%">Synchronous Mode</td>
<td width="15%">Option Set</td>
<td width="40%">Determined whether to call the API synchronously or asynchronously.</td>
<td width="15%">Synchronous</td>
</tr>
<tr>
<td width="30%">Request Mode</td>
<td width="15%">Option Set</td>
<td width="40%">The method for calling the API endpoint. E.g. POST, GET, PUT, PATCH etc.</td>
<td width="15%">GET</td>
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
<td width="30%">Response Headers</td>
<td width="20%">Text</td>
<td width="50%">A semicolon delimited list of headers returned from the API call.</td>
</tr>
<tr>
<td width="30%">Response Body</td>
<td width="20%">Text</td>
<td width="50%">The body of the response from the API call.</td>
</tr>
</tbody>
</table>