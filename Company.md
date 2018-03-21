### Description

* This class describes a company dealing in tuning, maintenance or restoration of cars..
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
<td align="center">The name of the company.</td>
</tr>

<tr>
<td align="center">Phone</td>
<td align="center">string</td>
<td align="center">public</td>
<td align="center">The company phone number.</td>
</tr>

<tr>
<td align="center">CompanyAddressId</td>
<td align="center">int</td>
<td align="center">public</td>
<td align="center">Address ID for 'one to one' relationship in Entity Framework Core.</td>
</tr>

<tr>
<td align="center">CompanyAddress</td>
<td align="center">CompanyAddress</td>
<td align="center">public</td>
<td align="center">Virtual address variable for 'one to one' relationship in Entity Framework Core.</td>
</tr>
</table>