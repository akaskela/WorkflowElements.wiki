This activity allows you to convert the entity that the workflow is being run against to a json string for use in a webhook call or using the Get Value from Json activity.

Examples:
<ul>
	<li>Send the entire current entity as a serialized Json string to a WebApi method.</li>
	<li>Store the current entity as json on a record in CDS / D365</li>
</ul>
<h2>Input Parameters</h2>
There are no input parameters.
<h2>Output Parameters</h2>
<table>
<tbody>
<tr>
<td width="30%"><strong>Parameter Name</strong></td>
<td width="20%"><strong>Type</strong></td>
<td width="50%"><strong>Description</strong></td>
</tr>
<tr>
<td width="30%">Stringified Entity</td>
<td width="20%">Text</td>
<td width="50%">The Json representation of the entity the workflow is currently being run against.</td>
</tr>
</tbody>
</table>