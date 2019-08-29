This activity let's you add recipients to an email, based on those records that come back in a query (optionally  filtering to just related records). The use case for this is where you want to send a single email to a group of recipients (contacts, accounts, users, etc), but the recipients are dynamic based on the current record.

<strong><span style="color: #ff0000;">Note:</span></strong> When you use this activity to update a Draft email, to send the email you need to call the activity "Email - Send Saved Email"

Examples:
<ul>
	<li>When an opportunity closes, email the Stakeholders and Sales Team.</li>
	<li>You have a workflow on an account to send an email, and you want to send it To everybody with a certain connection role, and CC everybody with a different role.</li>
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
<td width="30%">Email to Update</td>
<td width="15%">Email record</td>
<td width="40%">The email to add the recipients to.</td>
<td width="15%">{null}</td>
</tr>
<tr>
<td width="30%">Email Recipient Field</td>
<td width="15%">Option Set</td>
<td width="40%">The email field you want to add the recipients to (To, CC, BCC)</td>
<td width="15%">To</td>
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
<td width="30%"><strong>Parameter Name</strong></td>
<td width="20%"><strong>Type</strong></td>
<td width="50%"><strong>Description</strong></td>
</tr>
<tr>
<td width="30%">Number of Recipients Added</td>
<td width="20%">Whole Number</td>
<td width="50%">The number of records added as recipients in this activity.</td>
</tr>
</tbody>
</table>