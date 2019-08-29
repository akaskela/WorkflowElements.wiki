This activity will assign a record to a user or team returned by a query (optionally filtering to just related records). The native Assign step is pretty flexible but there are times where you don't know the designated record at design time.

Examples:
<ul>
	<li>When a record is created, assign it to the default team for the user's business unit.</li>
	<li>If an opportunity is over a certain amount, assign it to the user's manager's manager.</li>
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
<td width="30%">Record Reassigned</td>
<td width="20%">Boolean</td>
<td width="50%">Indicates if a new owner was assigned based on the query.</td>
</tr>
<tr>
<td width="30%">New Owner (Team)</td>
<td width="20%">Team</td>
<td width="50%">The team record the record was assigned to, if appropriate.</td>
</tr>
<tr>
<td width="30%">New Owner (User)</td>
<td width="20%">User</td>
<td width="50%">The user record the record was assigned to, if appropriate.</td>
</tr>
</tbody>
</table>