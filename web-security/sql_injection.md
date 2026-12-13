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

## Lab 3: SQL Injection UNION Attack, Determining the Number of Columns

We learned that the category input of the lab can be modified to treat our text as actual commands. In this case, we want to figure out how many columns a database might have. This uses `UNION` and `NULL`. NULL allows for any input (regardless if string or number) to be added because it is kind of just a placeholder. UNION adds the users results to the bottom of the results the database gives.

We progress with UNION by adding more NULLs:

```text
'+UNION+SELECT+NULL--           --> 500 Internal Server Error (Not enough columns)
'+UNION+SELECT+NULL,NULL--      --> 500 Internal Server Error (Not enough columns)
'+UNION+SELECT+NULL,NULL,NULL-- --> 200 OK (Exact number of columns)
```

The opening `'` closes the original string to allow us to add commands. UNION SELECT NULL tries to add NULL into the results, but it needs to match the amount of exact columns the database is querying so no data is weird. Upon adding 3 NULLS, we no longer get an error on the server's behalf. The final  `--` comment is to remove the rest of the query.

## Lab 4: SQL injection UNION attack, finding a column containing text

Using UNION SELECT, we can see what columns exist. We also might want to know what type of data it accepts. You do not have to keep the values as NULL; you can insert strings and see how the database responds.

```txt
'+UNION+SELECT+NULL,'ZumsN7',NULL--
```

Knowing there are three rows, we want to see if the column accepts strings. You replace each NULL at a time. In our case, we only had to try this twice with the second NULL.

## Lab 5: SQL injection attack, querying the database type and version on MySQL and Microsoft

This follows the concept with UNION we use above, but specifically now we want to find the database type and version for MySQL / Microsoft.

The process is the same: Close the original string and use UNION SELECT to verify how many columns there are, and if they accept text:

```txt
'+UNION+SELECT+'abc','def'#
```

This gives us `200 OK`, meaning we are working with two columns that accept text. A command exists that shows MySQL database versions, which is `@@version`. We can use that as one of the columns to query this information, keeping the other side null:

```txt
'+UNION+SELECT+@@version,+NULL#
```

This results in `8.0.42-0ubuntu0.20.04.1`.

## Lab 6: SQL injection UNION attack, retrieving data from other tables

Once again utilizing UNION, we can actually treat the columns as a legitimate query. After SELECT, we can choose a table. The first step of the process is seeing how many columns we even have, and if they show text:

```text
'+UNION+SELECT+NULL,NULL--        --> 200 OK (2 columns)
'+UNION+SELECT+'abc','def'--      --> 200 OK (Both columns are text)
```

Now with UNION SELECT, we can append table query results to the main query:

```text
'+UNION+SELECT+username,+password+FROM+users--
```

Scrolling down in the results show various usernames throughout the document including the password for `administrator`, which is `81vlplb22fio1f5o2b75`.

## Lab 7: SQL injection attack, listing the database contents on non-Oracle databases

Once again utilizing the SQL injection in the category filter, we want to find how many columns and the credential information a table has using a feature found in non-Oracle databases called `information_schema`:

- `information_schema`: A built-in metadata database that exists in most non-Oracle databases (PostgreSQL, MySQL, Microsoft SQL Server) that stores the names of all tables and columns in the database.
- `information_schema.tables` (column: `table_name`)
- `information_schema.columns` (columns: `column_name`, `table_name`)

We confirm that the table holds two column entries that take text:

```text
'+UNION+SELECT+'abc','def'--
```

Confirming the table takes two text values, we can use `information_schema.tables` to find the name of the table:

```text
'+UNION+SELECT+table_name,+NULL+FROM+information_schema.tables--
```

Scrolling down, you can find `users_arrjnc` which happens to be the table name. Knowing this, we can now select the columns of those tables:

```text
'+UNION+SELECT+column_name,+NULL+FROM+information_schema.columns+WHERE+table_name='users_arrjnc'--
```

Having the randomized column names available to us, we can now select all the information related to those columns from the table:

```text
'+UNION+SELECT+username_knzdkv,+password_racacx+FROM+users_arrjnc--
```

One of the results from this query is the username `administrator` with the password `40qlfrdf2w5pl92fkerk`, which we can use to log in.

## Lab 8: Visible error-based SQL injection using HTTP headers

Something that developers and many people often fail to realize is that HTTP headers can actually be a means of input as well, like a cookie. A server or app may log this cookie and do stuff based off it. In this specific lab, the database itself spews specific errors but can take queries from the `TrackingID` cookie header. 

We can append to the tracking cookie and show how it works with queries:

- `7DEfHhwCHT0aNLRC'` causes an error.
- `7DEfHhwCHT0aNLRC'--` is fine because the comment ignores the rest of the SQL; the prior was weird due to SQL afterwards.

Now we want to see how the database actually selects things. We want the database to treat our header query as legitimate, but show us an error with our wanted information afterwards because the SQL is weird.

- `7DEfHhwCHT0aNLRC' AND CAST((SELECT 1) AS int)--` gives an error telling us the query takes booleans and not integers.
- `7DEfHhwCHT0aNLRC' AND 1=CAST((SELECT 1) AS int)--` is true (1=1), so now we know the structure of this error query.
- `7DEfHhwCHT0aNLRC' AND 1=CAST((SELECT username FROM users) AS int)--` shows an error, but now it is due to the character limit. We can remove the ID itself to save space, since we are mainly working with the query feature.
- `' AND 1=CAST((SELECT username FROM users) AS int)--` gives an error, but only due to the fact we chose more than 1 row. If we limit it to 1 row, it should work.
- `' AND 1=CAST((SELECT username FROM users LIMIT 1) AS int)--`, which gives back the specific detailed error we want: `administartor` is not the valud syntax type. We know `administrator` exists now, so we can find the password based off this username.
- `' AND 1=CAST((SELECT password FROM users LIMIT 1) AS int)--` also fetches the password `elgwq8wc66xcpw685qm6` with the error.

## Concept: Blind injection based on messages or timing

As we learned, we can also utilize headers in some cases to do SQL injection. However, the results you receive might not be blatantly obvious. There may be no results that are shown to you, if at all. In these cases, people will use other means to see if their injections work, such as utilizing something that DOES trigger under certain conditions, or timing.

Suppose that if a application sees a request with a cookie ID that existed before, it sends the user a "Welcome Back!" message. This would be our success / failure queue: if a response has the message, the query works. This could be proved by testing a simple tauntology:

- `TrackingID=xyz' AND '1'='1` comes back as true, meaning the message pops up.
- `TrackingID=xyz' AND '1'='1` is false, so the message does not show up.

As long as the result is boolean, we can use this to our advantage. It can be used to confirm if tables exist:

- `TrackingId=xyz' AND (SELECT 'a' FROM users LIMIT 1)='a` comes back as true, confirming `users` exists.

'a' is used as a placeholder that can bypass column names to allow one to look at database names, since 'a' = 'a' is true.

`TrackingId=xyz' AND (SELECT 'a' FROM users WHERE username='administrator')='a` also makes the message show up, revealing administartor exists in the table as well.

Suppose there are no visuals cues. No welcome back message, no appended results, nothing. Instead, one could rely on the behavior of the app. In this case, how long the query takes before giving us a response. We can utilize `pg_sleep(10)--` to freeze the query for 10 seconds. This succeeding would mean that the header can take injections.

`TrackingId=x'||pg_sleep(10)--` closes the original query, but appends (`||` glues two strings of text together) to allow the user to do the 2nd query.


