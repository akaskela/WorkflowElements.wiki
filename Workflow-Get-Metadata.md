<span style="line-height:1.7;">This activity will give you all the information about the workflow that CRM should make available but doesn't. Things like "Who is running the workflow?" and "What's the ID of the record?"</span>

<span style="line-height:1.7;">Usage Examples:</span>
<ul>
	<li>You want to create a task for the workflow user</li>
	<li>You need the ID of the record the workflow is run on</li>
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
<td width="30%">Business Unit</td>
<td width="20%">A Business Unit record</td>
<td width="50%">The Business Unit that the calling user belongs to.</td>
</tr>
<tr>
<td width="30%">Organization ID</td>
<td width="20%">Text</td>
<td width="50%">The ID of the Organization that the entity belongs to.</td>
</tr>
<tr>
<td width="30%">Organization Name</td>
<td width="20%">Text</td>
<td width="50%">The name of the Organization that the entity belongs to.</td>
</tr>
<tr>
<td width="30%">Is Executing Offline</td>
<td width="20%">Boolean</td>
<td width="50%">Gets whether the plug-in is executing from the Microsoft Dynamics CRM for Microsoft Office Outlook with Offline Access client while it is offline.</td>
</tr>
<tr>
<td width="30%">Isolation Mode as Text</td>
<td width="20%">Text</td>
<td width="50%">The text value of the workflows isolation mode (None or Sandboxed).</td>
</tr>
<tr>
<td width="30%">Isolation Mode as Option Set</td>
<td width="20%">Option Set</td>
<td width="50%">An option set value for the isolation mode of the workflow; the easiest way to handle Check conditions.</td>
</tr>
<tr>
<td width="30%">Synchronous Mode as Text</td>
<td width="20%">Text</td>
<td width="50%">The text value of the workflow's synchronous mode (Synchronous or Asynchronous).</td>
</tr>
<tr>
<td width="30%">Synchronous Mode as Option Set</td>
<td width="20%">Option Set</td>
<td width="50%">An option set value of the workflow's synchronous mode; the easiest way to handle Check conditions.</td>
</tr>
<tr>
<td width="30%">Workflow Category as Text</td>
<td width="20%">Text</td>
<td width="50%">The text value of the workflow's category (Workflow or Dialog).</td>
</tr>
<tr>
<td width="30%">Workflow Category as Option Set</td>
<td width="20%">Option Set</td>
<td width="50%">An option set value of the workflow's category; the easiest way to handle Check conditions.</td>
</tr>
<tr>
<td width="30%">Workflow User</td>
<td width="20%">System User record</td>
<td width="50%">The system user account under which the current pipeline is executing</td>
</tr>
<tr>
<td width="30%">Workflow Depth</td>
<td width="20%">Whole Number</td>
<td width="50%">Gets the current depth of execution in the call stack.</td>
</tr>
<tr>
<td width="30%">Workflow Record - Entity Schema Name</td>
<td width="20%">Text</td>
<td width="50%">The schema name of the entity that the workflow is running on.</td>
</tr>
<tr>
<td width="30%">Workflow Record - Entity Display Name</td>
<td width="20%">Text</td>
<td width="50%">The display name of the entity on which the workflow is running.</td>
</tr>
<tr>
<td width="30%">Workflow Record - Object Type Code</td>
<td width="20%">Whole Number</td>
<td width="50%">The object type code / entity type code of the entity on which the workflow is running.</td>
</tr>
<tr>
<td width="30%">Workflow Record - Record ID</td>
<td width="20%">Text</td>
<td width="50%">The ID of the record which the workflow is running on.</td>
</tr>
</tbody>
</table>