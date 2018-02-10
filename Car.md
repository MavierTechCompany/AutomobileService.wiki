### Description

* This class describes a mass-produced car for the knowledge base.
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
<td align="center">BrandName</td>
<td align="center">string</td>
<td align="center">public</td>
<td align="center">The name of the car brand.</td>
</tr>

<tr>
<td align="center">Model</td>
<td align="center">string</td>
<td align="center">public</td>
<td align="center">The name of the car model.</td>
</tr>

<tr>
<td align="center">Horsepower</td>
<td align="center">int</td>
<td align="center">public</td>
<td align="center">The number of horsepower of the car.</td>
</tr>

<tr>
<td align="center">Generation</td>
<td align="center">int</td>
<td align="center">public</td>
<td align="center">The car's generation number.</td>
</tr>

<tr>
<td align="center">ProductionDate</td>
<td align="center">DateTime</td>
<td align="center">public</td>
<td align="center">Date of car production.</td>
</tr>

<tr>
<td align="center">BrandId</td>
<td align="center">Guid</td>
<td align="center">public</td>
<td align="center">Brand ID for relationship in Entity Framework.</td>
</tr>

<tr>
<td align="center">Brand</td>
<td align="center">Brand</td>
<td align="center">public</td>
<td align="center">Virtual brand variable for 'one to many' relationship in Entity Framework Core.</td>
</tr>

<tr>
<td align="center">Projects</td>
<td align="center">List&lt;Project&gt;</td>
<td align="center">public</td>
<td align="center">Virtual list of projects for 'one to many' relationship in Entity Framework Core.</td>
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
<td align="center">Car</td>
<td align="center">-</td>
<td align="center">public</td>
<td align="center">Constructor initializing all object fields, including those related to Entity Framework Core.</td>
</tr>

<tr>
<td align="center">Update</td>
<td align="center">void</td>
<td align="center">public</td>
<td align="center">The method used to update the model, horsepower, generation and date of production.</td>
</tr>

<tr>
<td align="center">SetBrandName</td>
<td align="center">void</td>
<td align="center">private</td>
<td align="center">A method for validating and setting the brand name. Throws an <i>ForbiddenValueException</i> if the name of the brand does not pass the validation.</td>
</tr>

<tr>
<td align="center">SetModel</td>
<td align="center">void</td>
<td align="center">private</td>
<td align="center">A method for validating and setting the model name. Throws an <i>ForbiddenValueException</i> if the name of the brand does not pass the validation.</td>
</tr>

<tr>
<td align="center">SetHorsepower</td>
<td align="center">void</td>
<td align="center">private</td>
<td align="center">A method for validating and setting the number of horsepower. Throws an <i>ForbiddenValueException</i> if the name of the brand does not pass validation.</td>
</tr>

<tr>
<td align="center">SetGeneration</td>
<td align="center">void</td>
<td align="center">private</td>
<td align="center">A method for validating and setting the generation number. Throws an <i>ForbiddenValueException</i> if the name of the brand does not pass validation.</td>
</tr>

<tr>
<td align="center">Equals</td>
<td align="center">bool</td>
<td align="center">public</td>
<td align="center">An overridden method to check if two objects are equal.</td>
</tr>

<tr>
<td align="center">IsEqual</td>
<td align="center">bool</td>
<td align="center">private</td>
<td align="center">A method that compares two objects for equality. Used by the <i>Equals()</i> method.</td>
</tr>

<tr>
<td align="center">GetHashCode</td>
<td align="center">int</td>
<td align="center">public</td>
<td align="center">An overridden method that returns the object's hashcode.</td>
</tr>
</table>