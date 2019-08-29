This activity lets you remove one or more line items from a quote, opportunity, order or invoice. The default behavior will remove all line items. To remove just a line item with a specific product, set the "Product to Remove (optional)" field. All line items with that product will be deleted. The number of deleted line items is set on the output parameter "Number of Products Removed".
<h2>Input Parameters</h2>
<table>
<tbody>
<tr>
<td width="30%"><strong>Parameter Name</strong></td>
<td width="20%"><strong>Type</strong></td>
<td width="50%"><strong>Description</strong></td>
</tr>
<tr>
<td width="30%">Invoice to Update</td>
<td width="20%">Invoice record</td>
<td width="50%">The invoice that should have the product removed.</td>
</tr>
<tr>
<td width="30%">Opportunity to Update</td>
<td width="20%">Opportunity record</td>
<td width="50%">The opportunity that should have the product removed.</td>
</tr>
<tr>
<td width="30%">Order to Update</td>
<td width="20%">Order record</td>
<td width="50%">The order that should have the product removed.</td>
</tr>
<tr>
<td width="30%">Quote to Update</td>
<td width="20%">Quote record</td>
<td width="50%">The quote that should get the product.</td>
</tr>
<tr>
<td width="30%">Product to Remove (optional)</td>
<td width="20%">Product record</td>
<td width="50%">Remove only line items with this product.</td>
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
<td width="30%">Number of Products Removed</td>
<td width="20%">Whole Number</td>
<td width="50%">The number of line items that were removed.</td>
</tr>
</tbody>
</table>