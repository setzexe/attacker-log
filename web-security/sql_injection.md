# SQL Injection (SQLi)

SQL Injection happens when someone tricks a website into running database commands by typing inputs into a regular input box. This could bypass logins, delete information, leak information, etc. SQL and the code structure may treat the input as part of the query, so any character that would affect the query would also affect its behavior.

## Lab: SQL Injection in `WHERE` Clause (Retrieving Hidden Data)

Since SQL runs off syntax, we can learn some terms.

- Single quotes (`'`) can break out a string.
- Comments (`--`) tell the database to ignore requirements after that syntax.
- A tauntology is a statement that is always true.

Take the original query: 

```sql
SELECT * FROM products WHERE category = 'Gifts' AND released = 1
```

In this case, `OR 1=1--`, or ` ' OR '1'='1--`works as a tauntology because it is always true. In a where clause, we can use this to make the clause always come out as true. In the case of the lab, `Burp Suite` was used to change the category in the HTTP request to ` ' OR '1'='1 ` to make it showcase stuff outside that category. It is not looking for that category anymore, it is looking for anything (TRUE).

```sql
SELECT * FROM products WHERE category = '' OR 1=1--' AND released = 1
```

The first quote closes the string, and the OR statement makes the query true. The comment ignores the AND.

This is worrisome with UPDATE or DELETE because that would affect every item in that database.

## Lab 2: SQL Injection Allowing Login Bypass

The goal of this lab is to log in to the application without knowing a specific set of credentials using SQL injection and assumed usernames. We can assume administrator is a valid username, but we would not know the password.

```sql
SELECT * FROM users WHERE username = 'username1' AND password = 'password2'
```

We can add the user name` administrator'-- `, which leads to:

```sql
SELECT * FROM users WHERE username = 'administrator'--' AND password = 'any_password'
```

Administrator works as a valid reason, making that part valid. However, we would not need the password check because we closed the string and commented everything else out. The query will hold true purely due to that username. 


