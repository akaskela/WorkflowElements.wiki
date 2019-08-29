This activity let's you run a given workflow on all the records that come back in a query (optionally filtering to just related records). Since you can only run child records on N:1 relationships in out of the box, this will let you run it on records with any relationship. Your query can have multiple links as well, so you can run the workflow on records several relationships away.

Examples:
<ul>
	<li>When a contact changes their address, run a workflow on all their open invoices (that workflow can update the invoice's shipping information from the account).</li>
	<li>When an account is updated, run a workflow on all active contacts associated with it.</li>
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
<td width="30%">Workflow to Run</td>
<td width="15%">Workflow record</td>
<td width="40%">The workflow you want to run.</td>
<td width="15%">{null}</td>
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
<td width="40%">A CRM query represented by FetchXML. If you copy and paste it from CRM, make sure to remove all the line breaks before you paste it in or CRM may cut off the text and the query won't be valid.</td>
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
<td width="30%">Number of Workflows Started</td>
<td width="20%">Whole Number</td>
<td width="50%">The number of workflows that were initiated for based on the query.</td>
</tr>
</tbody>
</table>