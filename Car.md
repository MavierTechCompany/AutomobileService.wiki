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
<th>Keywords</th>
<th>Description</th>
</tr>

<tr>
<td align="center">BrandName</td>
<td align="center">string</td>
<td align="center">public</td>
<td align="center">-</td>
<td align="center">The name of the car brand</td>
</tr>

<tr>
<td align="center">Model</td>
<td align="center">string</td>
<td align="center">public</td>
<td align="center">-</td>
<td align="center">The name of the car model</td>
</tr>

<tr>
<td align="center">Horsepower</td>
<td align="center">int</td>
<td align="center">public</td>
<td align="center">-</td>
<td align="center">The number of horsepower of the car</td>
</tr>

<tr>
<td align="center">Generation</td>
<td align="center">int</td>
<td align="center">public</td>
<td align="center">-</td>
<td align="center">The car's generation number</td>
</tr>

<tr>
<td align="center">ProductionDate</td>
<td align="center">DateTime</td>
<td align="center">public</td>
<td align="center">-</td>
<td align="center">Date of car production.</td>
</tr>

<tr>
<td align="center">BrandId</td>
<td align="center">Guid</td>
<td align="center">public</td>
<td align="center">-</td>
<td align="center">Brand ID for relationship in Entity Framework.</td>
</tr>

<tr>
<td align="center">Brand</td>
<td align="center">Brand</td>
<td align="center">public</td>
<td align="center">virtual</td>
<td align="center">Brand ID for 'one to many' relationship in Entity Framework Core.</td>
</tr>

<tr>
<td align="center">Projects</td>
<td align="center">List&lt;Project&gt;</td>
<td align="center">public</td>
<td align="center">virtual</td>
<td align="center">List of projects for 'one to many' relationship in Entity Framework Core.</td>
</tr>
</Table>
