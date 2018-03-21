### Description

* This class is a base to all model-classes in _AutomobileService_.
* This class is responsible for delivering base properties and methods to other model-classes.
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
<td align="center">Id</td>
<td align="center">int</td>
<td align="center">public</td>
<td align="center">Id of the object/entity.</td>
</tr>

<tr>
<td align="center">CreatedAt</td>
<td align="center">DateTime</td>
<td align="center">public</td>
<td align="center">Date of the object/entity creation.</td>
</tr>

<tr>
<td align="center">UpdatedAt</td>
<td align="center">DateTime</td>
<td align="center">public</td>
<td align="center">The date the object/entity was updated.</td>
</tr>

<tr>
<td align="center">Deleted</td>
<td align="center">bool</td>
<td align="center">public</td>
<td align="center">A flag indicating the deletion of an object/entity.</td>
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
<td align="center">Entity</td>
<td align="center">-</td>
<td align="center">public</td>
<td align="center">Constructor initializing all object fields.</td>
</tr>

<tr>
<td align="center">Delete</td>
<td align="center">void</td>
<td align="center">public</td>
<td align="center">A method that sets the delete flag to true.</td>
</tr>
</table>