## Data Tables
Data tables are used to organize data in a logical way. Accessible tables need HTML markup that indicates header cells, data cells, and defines their relationship. This information is used to assistive technologies to provide context to users.

Headers cells must be marked up with `<th>`, and data cells with <td> to make tables accessible. For more complex tables, explicit associations may be needed using `scope`, `id`, and `headers` attributes.

### Tables with one header
For tables with content that is easy to distinguish, mark up header cells with <th> and data cells with <td> elements.
This type of table that has one simple header for rows or one simple header for columns.

#### Example 1: Table with header cells in the top row only

#### Example 2: Table with header cells in the first column only

#### Example 3: Table with ambiguous data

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