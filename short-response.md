# Short Response: Schema Design and Normalization

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

The table below stores data for a library's checkout system. Identify every normalization rule it violates and describe how you would fix the schema. You do not need to write SQL — describe the tables you would create and why.

| checkout_id | patron_id | patron_name | patron_email     | book_id | book_title                | author_name       | genres                   |
| ----------- | --------- | ----------- | ---------------- | ------- | ------------------------- | ----------------- | ------------------------ |
| 1           | 10        | Maya Patel  | maya@email.com   | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |
| 2           | 11        | Jordan Kim  | jordan@email.com | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 3           | 10        | Maya Patel  | maya@email.com   | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 4           | 12        | Sam Torres  | sam@email.com    | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |

**Your answer:**

---
- This table is completly redundant. The first rule being atomicity, in the genres column there are multiple values in one row when its supposed to be only one single indivisible value. The second rule it breaks is primary key dependency, each non key column row depend on the primary key but in this table the patron_name depends on the patron_id and the book_title depends on the book_id. The third rule it breaks is the dependancy rule. author_name is determined by the book_id therefore, the author_id is unneccessary and can be moved to another table. To fix this we could divide them into four distinct tables. A checkout table that is linked to each table which references each table using their id. A genres table to handle the multiple values in one row, building the many to many relationship between books and genres. A books table that keeps who checks the books out independent. And finally, a patrons table that stores users info once which eliminates the task of having to update the address many different times if it was to be changed.
## Question 2

Explain the difference between one-to-many relationships and many-to-many relationships by providing a real world example of each. Then describe how each is represented in a relational database. Use the term "association/bridge" table in your response.

**Your answer:**

---
- A one to many relationship is where one table can have multiple instances of another table while that second table only has one instance of the first table. For example, one team may have multiple players but those players only play for one time.
- A many to many relationship is where two tables have multiple instances of each other. For example

## Question 3

What is referential integrity? How does PostgreSQL enforce it, and why does this enforcement determine the order in which you must create — and drop — tables?

**Your answer:**

---

## Question 4

Why does an association table need a `UNIQUE (col1, col2)` constraint on its two foreign key columns? What specific problem does this prevent, and why wouldn't making each column individually `UNIQUE` solve it?

**Your answer:**

---
