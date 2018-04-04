### Description

* This class describes address of a company dealing in tuning, maintenance or restoration of cars.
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
<td align="center">Country</td>
<td align="center">string</td>
<td align="center">public</td>
<td align="center">The name of the country in which the company is located.</td>
</tr>

<tr>
<td align="center">State</td>
<td align="center">string</td>
<td align="center">public</td>
<td align="center">The name of the state / voivodeship in which the company is located.</td>
</tr>

<tr>
<td align="center">Town</td>
<td align="center">string</td>
<td align="center">public</td>
<td align="center">The name of the town in which the company is located.</td>
</tr>

<tr>
<td align="center">Street</td>
<td align="center">string</td>
<td align="center">public</td>
<td align="center">The name of the street where the company is located.</td>
</tr>

<tr>
<td align="center">BuildingNumber</td>
<td align="center">int</td>
<td align="center">public</td>
<td align="center">The number of the building located at the indicated street.</td>
</tr>

<tr>
<td align="center">FlatNumber</td>
<td align="center">int</td>
<td align="center">public</td>
<td align="center">The number of the flat in the indicated building.</td>
</tr>

<tr>
<td align="center">ZipCode</td>
<td align="center">string</td>
<td align="center">public</td>
<td align="center">Zip code of the city in which the company is located.</td>
</tr>

<tr>
<td align="center">CompanyId</td>
<td align="center">int</td>
<td align="center">public</td>
<td align="center">Company ID for 'one to one' relationship in Entity Framework Core.</td>
</tr>

<tr>
<td align="center">Company</td>
<td align="center">Company</td>
<td align="center">public</td>
<td align="center">Virtual company variable for 'one to one' relationship in Entity Framework Core.</td>
</tr>
</table>

### Methods

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Access</th>
<th>Description</th>
</tr>

<tr>
<td align="center">CompanyAddress</td>
<td align="center">-</td>
<td align="center">public</td>
<td align="center">Constructor initializing all object fields, including those related to Entity Framework Core.</td>
</tr>


</table>