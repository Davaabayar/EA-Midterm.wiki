Welcome to the EA-Midterm wiki!

First, let’s identify the associations between the tables from the diagram.

<img src="https://github.com/Davaabayar/EA-Midterm/blob/master/Task1.PNG"/>

There are 5 associations in this diagram.
! Association between users and item tables is blurred for some reason but it’s there because there is **user_id **field in the item table. As shown in the diagram. Associations are identified in the following image.

![Associations](https://raw.githubusercontent.com/Davaabayar/EA-Midterm/master/Task1-associations.png)

Now let's analyze each association. Using the given diagram.
![](https://github.com/Davaabayar/EA-Midterm/blob/master/ERD.PNG)

My logical flow was like this?
1. Choose the identified association. /Thing to tackle/
2. Are the associated tables are joined by a table or column?
3. The logical meaning of the association in terms of cardinality.
4. Based on the step 2 and 3 what kind of association mapping we can use to do ORM. 
5. How to annotate the domain models based on step 4?

<table width="100%">
<tr>
<th>#</th>
<th>Identified association from the diagram
or interesting part of the diagram.</th>
<th>Is tables joined by table or column?
Which means join column or join table?</th>
<th>Logical meaning of the association?</th>
<th>What kind of relation it mean?</th>
</tr>
<tr>
<td>1</td>
<td>category_items</td>
<td>Join Table</td>
<td>Item has **Many **Categories
Categories has **Many **Items
</td>
<td>ManyToMany 
Table</td>
</tr>
<tr>
<td>2</td>
<td>comment_items</td>
<td>Table</td>
<td>**Many **comments have **One **Item
**One **Item has **Many **Comments
</td>
<td>ManyToOne & OneToMany  Join Table
</td>
</tr>
<tr>
<td>3</td>
<td>Comment.user_USER_ID
</td>
<td>Column</td>
<td>**One **User has **Many **Comments
**Many **Comments belong to **One **User
</td>
<td>OneToMany & ManyToOne
Join Column
</td>
</tr>
<tr>
<td>4</td>
<td>Address.user_id</td>
<td>Column</td>
<td>**One** User has **Many **Address
**Many **Address belong to **One **User
</td>
<td>OneToMany & ManyToOne
Join Column
</td>
</tr>
<tr>
<td>5</td>
<td>Item.user_id</td>
<td>Column</td>
<td>**One **User has **Many **Item
**Many **Item belong to **One **User
</td>
<td>OneToMany & ManyToOne
Join Column
</td>
</tr>
</table>