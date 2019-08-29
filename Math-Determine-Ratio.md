This activity takes two numbers and returns the ratio between those number, as well as the numeric components so you can put them in text. The input is a decimal field but it will accept any numeric field in CRM, including whole number, decimal, float, double and Money.

<strong>Example</strong>

You have a workflow to email sales effectiveness for the past week. Your workflow already uses "Query - Get a Single Value" to get the number of opportunities won vs total opportunities closed

Input:
<ul>
	<li>Value 1 = Result of the number won (12)</li>
	<li>Value 2 = Result of the number closed (66)</li>
</ul>
Result:
<ul>
	<li>Ratio Value 1 = 1</li>
	<li>Ratio Value 2 = 5.5</li>
	<li>Ratio Expression (text) = 1:5.5</li>
	<li>Ratio Evaluated = True</li>
</ul>
With this examples, you could take the results and set text such as:

{Ratio Value 1} opportunity Won out of every {Ratio Value 2} opportunities.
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
<td width="30%">Value 1</td>
<td width="15%">Decimal</td>
<td width="40%">The value to be evaluated in the ratio</td>
<td width="15%"></td>
</tr>
<tr>
<td width="30%">Value 2</td>
<td width="15%">Decimal</td>
<td width="40%">The value to be evaluated in the ratio</td>
<td width="15%"></td>
</tr>
<tr>
<td width="30%">Number of Significant Digits</td>
<td width="15%">Option Set</td>
<td width="40%">For Ratio Value 2, the number of significant digits to be included.</td>
<td width="15%">{not specified}</td>
</tr>
<tr>
<td width="30%">Number of Decimal Places</td>
<td width="15%">Option Set</td>
<td width="40%">For Ratio Value 2, the number of decimal places to be included.</td>
<td width="15%">{not specified}</td>
</tr>
</tbody>
</table>
<h2>Output Parameters</h2>
<table>
<tbody>
<tr>
<td width="30%">Parameter Name</td>
<td width="20%">Type</td>
<td width="50%">Description</td>
</tr>
<tr>
<td width="30%">Ratio Value 1</td>
<td width="20%">Decimal</td>
<td width="50%">The first part of the ratio expression (antecedent). This will be 1 if the values could be evaluated.</td>
</tr>
<tr>
<td width="30%">Ratio Value 2</td>
<td width="20%">Decimal</td>
<td width="50%">The second part of the ratio expression (consequent).</td>
</tr>
<tr>
<td width="30%">Ratio Expression</td>
<td width="20%">Decimal</td>
<td width="50%">The resulting ratio expressed as "A:B"</td>
</tr>
<tr>
<td width="30%">Ratio Evaluated</td>
<td width="20%">Boolean</td>
<td width="50%">If the numbers provided could be evaluated as a ratio.</td>
</tr>
</tbody>
</table>