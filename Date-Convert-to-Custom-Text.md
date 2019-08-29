Out of the box, when you try to use a datetime field as text in an email template, you just end up with the date part of it formatted based on your culture ("8/9/2016" or something similar). This activity lets you pass in a datetime from CRM, and a whole lot of configuration options, to format up a datetime any way you want. The input parameters are friendly drop downs with details about what you'll get for each option.

Usage Examples:
<ul>
	<li>For a date, you want the text value formatted Sunday, September 5.</li>
	<li>For a date, you want the text value formatted 20160908 1143AM (GMT -0500) Eastern Standard Time</li>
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
<td width="30%">Date to Modify</td>
<td width="15%">Date Time</td>
<td width="40%">The datetime that you want formatted</td>
<td width="15%">{null}</td>
</tr>
<tr>
<td width="30%">Time Zone for Display</td>
<td width="15%">Option Set</td>
<td width="40%">The timezone that the datetime should be formatted to. Can be a dynamic or one of the 75 static values supported by CRM:
- The User Running the Worklfow
- The Owner of the Record
- (GMT-10:00) Hawaii</td>
<td width="15%">The User Running the Workflow</td>
</tr>
<tr>
<td width="30%">First part 1</td>
<td width="15%">Option Set</td>
<td width="40%">The first part of the final resulting text. Can be any part of the datetime or a spacer.</td>
<td width="15%">Day - The day of the month from 1 - 31 ("d")</td>
</tr>
<tr>
<td width="30%">...then part 2</td>
<td width="15%">Option Set</td>
<td width="40%">The next part of the resulting text. Can be any part of the datetime or a spacer.</td>
<td width="15%">Nothing</td>
</tr>
<tr>
<td width="30%">...then part 3</td>
<td width="15%">Option Set</td>
<td width="40%">The next part of the resulting text. Can be any part of the datetime or a spacer.</td>
<td width="15%">Nothing</td>
</tr>
<tr>
<td width="30%">...then part 4</td>
<td width="15%">Option Set</td>
<td width="40%">The next part of the resulting text. Can be any part of the datetime or a spacer.</td>
<td width="15%">Nothing</td>
</tr>
<tr>
<td width="30%">...then part 5</td>
<td width="15%">Option Set</td>
<td width="40%">The next part of the resulting text. Can be any part of the datetime or a spacer.</td>
<td width="15%">Nothing</td>
</tr>
<tr>
<td width="30%">...then part 6</td>
<td width="15%">Option Set</td>
<td width="40%">The next part of the resulting text. Can be any part of the datetime or a spacer.</td>
<td width="15%">Nothing</td>
</tr>
<tr>
<td width="30%">...then part 7</td>
<td width="15%">Option Set</td>
<td width="40%">The next part of the resulting text. Can be any part of the datetime or a spacer.</td>
<td width="15%">Nothing</td>
</tr>
<tr>
<td width="30%">...then part 8</td>
<td width="15%">Option Set</td>
<td width="40%">The next part of the resulting text. Can be any part of the datetime or a spacer.</td>
<td width="15%">Nothing</td>
</tr>
<tr>
<td width="30%">...then part 9</td>
<td width="15%">Option Set</td>
<td width="40%">The next part of the resulting text. Can be any part of the datetime or a spacer.</td>
<td width="15%">Nothing</td>
</tr>
<tr>
<td width="30%">...then part 10</td>
<td width="15%">Option Set</td>
<td width="40%">The next part of the resulting text. Can be any part of the datetime or a spacer.</td>
<td width="15%">Nothing</td>
</tr>
<tr>
<td width="30%">...then part 11</td>
<td width="15%">Option Set</td>
<td width="40%">The next part of the resulting text. Can be any part of the datetime or a spacer.</td>
<td width="15%">Nothing</td>
</tr>
<tr>
<td width="30%">...then part 12</td>
<td width="15%">Option Set</td>
<td width="40%">The next part of the resulting text. Can be any part of the datetime or a spacer.</td>
<td width="15%">Nothing</td>
</tr>
<tr>
<td width="30%">...then part 13</td>
<td width="15%">Option Set</td>
<td width="40%">The next part of the resulting text. Can be any part of the datetime or a spacer.</td>
<td width="15%">Nothing</td>
</tr>
<tr>
<td width="30%">...then part 14</td>
<td width="15%">Option Set</td>
<td width="40%">The next part of the resulting text. Can be any part of the datetime or a spacer.</td>
<td width="15%">Nothing</td>
</tr>
<tr>
<td width="30%">...then part 15</td>
<td width="15%">Option Set</td>
<td width="40%">The next part of the resulting text. Can be any part of the datetime or a spacer.</td>
<td width="15%">Nothing</td>
</tr>
<tr>
<td width="30%">...then part 16</td>
<td width="15%">Option Set</td>
<td width="40%">The next part of the resulting text. Can be any part of the datetime or a spacer.</td>
<td width="15%">Nothing</td>
</tr>
<tr>
<td width="30%">...then part 17</td>
<td width="15%">Option Set</td>
<td width="40%">The next part of the resulting text. Can be any part of the datetime or a spacer.</td>
<td width="15%">Nothing</td>
</tr>
<tr>
<td width="30%">...then part 18</td>
<td width="15%">Option Set</td>
<td width="40%">The next part of the resulting text. Can be any part of the datetime or a spacer.</td>
<td width="15%">Nothing</td>
</tr>
<tr>
<td width="30%">...then part 19</td>
<td width="15%">Option Set</td>
<td width="40%">The next part of the resulting text. Can be any part of the datetime or a spacer.</td>
<td width="15%">Nothing</td>
</tr>
<tr>
<td width="30%">...then part 20</td>
<td width="15%">Option Set</td>
<td width="40%">The next part of the resulting text. Can be any part of the datetime or a spacer.</td>
<td width="15%">Nothing</td>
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
<td width="30%">Formatted Date</td>
<td width="20%">Text</td>
<td width="50%">The datetime value as text, based on the input formats.</td>
</tr>
</tbody>
</table>