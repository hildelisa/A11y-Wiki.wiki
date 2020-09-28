## Data Tables
Data tables are used to organize data in a logical way. Accessible tables need HTML markup that indicates header cells, data cells, and defines their relationship. This information is used to assistive technologies to provide context to users.

Headers cells must be marked up with `<th>`, and data cells with <td> to make tables accessible. For more complex tables, explicit associations may be needed using `scope`, `id`, and `headers` attributes.

### Tables with one header
For tables with content that is easy to distinguish, mark up header cells with `<th>` and data cells with `<td>` elements.
This type of table that has one simple header for rows or one simple header for columns.

#### Example 1: Table with unambiguous data
The following table of concerts has the cells in the first row marked up using the `<th>` element. This is only acceptable because it is such a small table and the data itself is distinctly different in each column so that the relationship between the header and data cells is evident.
<table>
	<tr>
		<th>Date</th>
		<th>Event</th>
		<th>Venue</th>
	</tr>
	<tr>
		<td>12 February</td>
		<td>Waltz with Strauss</td>
		<td>Main Hall</td>
	</tr>
	<tr>
		<td>24 February</td>
		<td>The Obelisks</td>
		<td>West Wing</td>
	</tr>
</table>

```
<table>
	<tr>
		<th>Date</th>
		<th>Event</th>
		<th>Venue</th>
	</tr>
	<tr>
		<td>12 February</td>
		<td>Waltz with Strauss</td>
		<td>Main Hall</td>
	</tr>
	[…]
</table>
```
#### Example 2: Table with ambiguous content or with both column and row headings
In this example, the data (first name, last name, and city) can’t be distinguished from one another without knowing which header each corresponds to. The `scope` attribute with the value `col` defines the direction of the header cells and associates them with the corresponding data cells. The `scope` attribute is also needed for larger tables with one header row or column.
<table>
  <caption>Teddy bear collectors:</caption>
  <tr>
    <th scope="col">Last Name</th>
    <th scope="col">First Name</th>
    <th scope="col">City</th>
  </tr>
  <tr>
    <td>Phoenix</td>
    <td>Imari</td>
    <td>Henry</td>
  </tr>
  <tr>
    <td>Zeki</td>
    <td>Rome</td>
    <td>Min</td>
  </tr>
  <tr>
    <td>Apirka</td>
    <td>Kelly</td>
    <td>Brynn</td>
  </tr>
</table>

```
<table>
  <caption>Teddy bear collectors:</caption>
  <tr>
    <th scope="col">Last Name</th>
    <th scope="col">First Name</th>
    <th scope="col">City</th>
  </tr>
  <tr>
    <td>Phoenix</td>
    <td>Imari</td>
    <td>Henry</td>
  </tr>
  <tr>
    <td>Zeki</td>
    <td>Rome</td>
    <td>Min</td>
  </tr>
  <tr>
    <td>Apirka</td>
    <td>Kelly</td>
    <td>Brynn</td>
  </tr>
</table>
```

### Tables with two headers

### Tables with irregular headers 

### Tables with multi-level headers

### Caption & Summary
Captions and summaries provide information that can help users find, navigate, and understand tables. 
* A **caption** functions like a heading for a table. Captions help users to find a table and understand what it´s about and decide if they want to read. The caption is provided by the `<caption>` element.

#### Example of caption: The caption element is placed directly as a child of the table element.
<table>
  <caption>Concerts</caption>
  <tr>
    <th>Date</th>
    <th>Event</th>
    <th>Venue</th>
  </tr>
  <tr>
    <td>12 Feb</td>
     <td>Waltz with Strauss</td>
     <td>Main Hall</td>
   </tr>
 </table>

```
<table>
  <caption>Concerts</caption>
  <tr>
    <th>Date</th>
    <th>Event</th>
    <th>Venue</th>
  </tr>
  <tr>
    <td>12 Feb</td>
    <td>Waltz with Strauss</td>
    <td>Main Hall</td>
  </tr>
</table>
```

* A **summary** conveys information about the organization of the data in a table and helps to navigate it. A summary is usually only needed for complex tables.
#### Approach 1: Nesting summary inside the caption element

#### Approach 2: Using aria-describedby to provide a table summary

#### Approach 3: Using the summary attribute


## Layout Tables
As a general rule, tables aren´t meant to be used for layout purposes. A best practice is to use Cascading Style Sheets (CSS) for visual presentation.