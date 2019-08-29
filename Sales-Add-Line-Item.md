This activity lets you add a product to a quote, opportunity, order or invoice.

To add an existing product, set the fields “Product to Add and” and “Unit of Measure”. You can override the price (and set Is Price Overridden) by setting Price per Unit.

For a write-in product, set the fields “or Write-In Product Name and” and “Price per Unit”.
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
<td width="50%">The invoice that should get the product.</td>
</tr>
<tr>
<td width="30%">Opportunity to Update</td>
<td width="20%">Opportunity record</td>
<td width="50%">The opportunity that should get the product.</td>
</tr>
<tr>
<td width="30%">Order to Update</td>
<td width="20%">Order record</td>
<td width="50%">The order that should get the product.</td>
</tr>
<tr>
<td width="30%">Quote to Update</td>
<td width="20%">Quote record</td>
<td width="50%">The quote that should get the product.</td>
</tr>
<tr>
<td width="30%">Product to Add and</td>
<td width="20%">Product record</td>
<td width="50%">The product to add to the quote. Required for non-write in product.</td>
</tr>
<tr>
<td width="30%">Unit of Measure</td>
<td width="20%">UOM record</td>
<td width="50%">The UOM to be set on the quote detail. Required for non-write in product.</td>
</tr>
<tr>
<td width="30%">or Write-In Product Name and</td>
<td width="15%">Text</td>
<td width="40%">The name of the product if you’re using a write-in product. Required for a write-in product.</td>
</tr>
<tr>
<td width="30%">Price per Unit</td>
<td width="15%">Currency</td>
<td width="40%">Required for write-in product. If you set this amount for a non-write in product, it will set the write-in price for the existing product.</td>
</tr>
<tr>
<td width="30%">Quantity</td>
<td width="15%">Decimal</td>
<td width="40%">The quantity for the detail record</td>
</tr>
<tr>
<td width="30%">Manual Discount</td>
<td width="15%">Currency</td>
<td width="40%">The manual discount amount to set on the line item</td>
</tr>
<tr>
<td width="30%">Tax</td>
<td width="15%">Currency</td>
<td width="40%">The tax amount to set on the line item</td>
</tr>
<tr>
<td width="30%">Description</td>
<td width="15%">Text</td>
<td width="40%">The description field on the line item</td>
</tr>
<tr>
<td width="30%">Request Delivery by (quote or order)</td>
<td width="15%">Date Time</td>
<td width="40%">For an order or quote only, the requestdeliveryby field on the line item.</td>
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
<td width="30%">Product has been Added</td>
<td width="20%">Boolean</td>
<td width="50%">Indicates if the line item was successfully created.</td>
</tr>
</tbody>
</table>