This activity lets you specify filters on how to find multiple attachments and attach them to the email. The activity will look for the file on the entity which the workflow is running.

Examples:
<ul>
	<li>An account workflow generates an document from a Word Template then email it to the primary contact.</li>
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
<td width="30%">Email to Attach Files</td>
<td width="15%">Lookup (Email)</td>
<td width="40%">The email to attach the file to</td>
<td width="15%">{null}</td>
</tr>
<tr>
<td width="30%">Max # of attachments (up to 20)</td>
<td width="15%">Whole Number</td>
<td width="40%">The max number of documents that can be attached. There's a hard limit of 20.</td>
<td width="15%">{null}</td>
</tr>
<tr>
<td width="30%">Filename can't contain... (optional)</td>
<td width="15%">Text</td>
<td width="40%">If you want to exclude files that contain this text. You can use a pipe character '|' to separate multiple terms to exclude. Ex: Internal|Private will ignore file names that contain either of those words.</td>
<td width="15%">{null}</td>
</tr>
<tr>
<td width="30%">Filename must contain... (optional)</td>
<td width="15%">Text</td>
<td width="40%">If you want to match some or all of a filename. Does not accept wildcards, it's a Contains match. Ex: .docx or Account Summary</td>
<td width="15%">{null}</td>
</tr>
<tr>
<td width="30%">Only as far back as {value}</td>
<td width="15%">Whole Number</td>
<td width="40%">The numeric part of how recent a note has to be created in order to be considered. Ex: 5 minutes, 3 days, 2 years.</td>
<td width="15%">5</td>
</tr>
<tr>
<td width="30%">Only as far back as {units}</td>
<td width="15%">Option Set</td>
<td width="40%">The term part of how recent a note has to be created in order to be considered. Ex: 5 minutes, 3 days, 2 years.</td>
<td width="15%">Minutes</td>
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
<td width="30%"># of Documents Attached</td>
<td width="20%">Whole Number</td>
<td width="50%">The number of documents that were attached to the email.</td>
</tr>
</tbody>
</table>