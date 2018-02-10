### Description

* This class describes a comment to the project, created by the user.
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
<td align="center">CommentText</td>
<td align="center">string</td>
<td align="center">public</td>
<td align="center">The content of the comment.</td>
</tr>

<tr>
<td align="center">CreatedAt</td>
<td align="center">DateTime</td>
<td align="center">public</td>
<td align="center">The date the comment was created.</td>
</tr>

<tr>
<td align="center">Deleted</td>
<td align="center">bool</td>
<td align="center">public</td>
<td align="center">A logical variable that indicates the removal of the comment.</td>
</tr>

<tr>
<td align="center">CommenterId</td>
<td align="center">Guid</td>
<td align="center">public</td>
<td align="center">User ID 'one to many' relationship in Entity Framework Core.</td>
</tr>

<tr>
<td align="center">ProjectID</td>
<td align="center">Guid</td>
<td align="center">public</td>
<td align="center">Project ID for 'one to many' relationship in Entity Framework Core.</td>
</tr>

<tr>
<td align="center">Commenter</td>
<td align="center">User</td>
<td align="center">public</td>
<td align="center">Virtual user variable for 'one to many' relationship in Entity Framework Core.</td>
</tr>

<tr>
<td align="center">Project</td>
<td align="center">Project</td>
<td align="center">public</td>
<td align="center">Virtual project variable for 'one to many' relationship in Entity Framework Core.</td>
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
<td align="center">Comment</td>
<td align="center">-</td>
<td align="center">public</td>
<td align="center">Constructor initializing all object fields, including those related to Entity Framework Core.</td>
</tr>

<tr>
<td align="center">SetCommentText</td>
<td align="center">void</td>
<td align="center">private</td>
<td align="center">A method for validating and setting the comment content. Throws an <i>ForbiddenValueException</i> if the context of the comment does not pass the validation.</td>
</tr>

<tr>
<td align="center">SetStartDate</td>
<td align="center">void</td>
<td align="center">private</td>
<td align="center">A method for validating and setting the brand start date. Throws an <i>ForbiddenValueException</i> if the brand start date does not pass the validation.</td>
</tr>

<tr>
<td align="center">Delete</td>
<td align="center">Comment</td>
<td align="center">public</td>
<td align="center">A method to mark a comment as deleted.</td>
</tr>
</table>