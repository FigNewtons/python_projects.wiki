# Working with databases in Python 3

## sqlite3

If you're working on a simple project with a small backend, sqlite3 may be a good option. There is native support both in Linux (Ubuntu) and python3. Here is an abbreviated version of the tutorial found in the [documentation](https://docs.python.org/3.3/library/sqlite3.html):

```python
import sqlite3

# Our data to populate the Users table
user_info = [  (1, 'fignewtons', 20),
               (2, 'rickybobby', 35),
               (3, 'moot', 1337),
               (4, 'whisperofadream', 2016) ]

conn = sqlite3.connect('test.db')
cursor = conn.cursor()

cursor.execute('''
    CREATE TABLE Users (
        id        integer PRIMARY KEY,
        username  text,
        age       integer
    )
''')

for user in user_info:
    cursor.execute("INSERT INTO Users VALUES (?, ?, ?)", user)

# Permanently save the above changes to test.db
conn.commit()


cursor.execute("SELECT * FROM Users ORDER BY age DESC")
for row in cursor:
    print(row)

cursor.close()
conn.close()

```
First, we import the library and create a Connection object. With this, we create a Cursor object that handles all of the SQL statements. Notice that we simply treat SQL statements as strings and run _execute()_. For read operations, the cursor can provide us the result set in three ways:

1. Treat _cursor_ as an iterator (as shown above)
2. Save the entire result set as a variable (i.e. _result = cursor.fetchall()_)
3. Use _fetchone()_ instead for one row at a time

It is good practice to use parameter substitution for queries rather than string formatting. Parameter substitution can be the question mark way, or named. It's up to you.

For creates, updates, or deletes (anything that changes the database itself), _execute()_ does not actually do anything. Instead, we must commit the changes using the connection. This has several implications. First, all previous executes are bundled together as one transaction. Two, if we made a mistake before committing, we can rollback to the last commit via _conn.rollback()_. Third, until the transaction is complete, no other connection object can see what changes we've made. 


