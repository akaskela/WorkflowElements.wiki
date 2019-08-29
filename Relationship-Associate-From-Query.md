This activity allows you to associate multiple records together on a Many to Many relationship. The record the workflow runs on is one side of the Many to Many relationship, and a query defines the records to associate with it. This supports <a href="https://kaskela.wordpress.com/how-to-limit-query-result-to-related-records/" target="_blank" rel="noopener">filtering to just related records</a>.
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
<td width="30%">Relationship Name</td>
<td width="15%">Text</td>
<td width="40%">The name of the N:N relationship, from the customizations area.</td>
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
<td width="30%"># of Relationships Changes</td>
<td width="20%">Whole Number</td>
<td width="50%">The number of records associated in this action.</td>
</tr>
</tbody>
</table>
 