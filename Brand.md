### Description

* This class describes the brand of a mass-produced car for the knowledge base.
* This class is responsible for modeling the table representation in the database.
* This class contains methods responsible for acting on it.
* This class inherits from the Entity class.

### Properties

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Access</th>
<th>Description</th>
</tr>

<tr>
<td align="center">Name</td>
<td align="center">string</td>
<td align="center">public</td>
<td align="center">The name of the brand.</td>
</tr>

<tr>
<td align="center">StartDate</td>
<td align="center">DateTime</td>
<td align="center">public</td>
<td align="center">Date of the brand's existence.</td>
</tr>

<tr>
<td align="center">EndDate</td>
<td align="center">DateTime?</td>
<td align="center">public</td>
<td align="center">The end date of the existence of the brand.</td>
</tr>

<tr>
<td align="center">Cars</td>
<td align="center">List&lt;Car&gt;</td>
<td align="center">public</td>
<td align="center">Virtual list of cars for 'one to many' relationship in Entity Framework Core.</td>
</tr>
</Table>

### Methods

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Access</th>
<th>Description</th>
</tr>

<tr>
<td align="center">Brand</td>
<td align="center">-</td>
<td align="center">public</td>
<td align="center">Constructor initializing all object fields, including those related to Entity Framework Core.</td>
</tr>

<tr>
<td align="center">Update</td>
<td align="center">void</td>
<td align="center">public</td>
<td align="center">The method for updating the brand name, the start date and the end date of existence.</td>
</tr>

<tr>
<td align="center">SetName</td>
<td align="center">void</td>
<td align="center">private</td>
<td align="center">A method for validating and setting the brand name. Throws an <i>ForbiddenValueException</i> if the name of the brand does not pass the validation.</td>
</tr>

<tr>
<td align="center">SetStartDate</td>
<td align="center">void</td>
<td align="center">private</td>
<td align="center">A method for validating and setting the brand start date. Throws an <i>ForbiddenValueException</i> if the brand start date does not pass the validation.</td>
</tr>

<tr>
<td align="center">SetEndDate</td>
<td align="center">void</td>
<td align="center">private</td>
<td align="center">A method for validating and setting the brand end date. Throws an <i>ForbiddenValueException</i> if the brand end date does not pass the validation.</td>
</tr>
</table>