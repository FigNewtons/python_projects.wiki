# Working with databases in Python 3

## DB-API and Interfaces

Let's begin by pointing out that any python-based library you use will implement the Database API, as described in [PEP 0249](https://www.python.org/dev/peps/pep-0249/). This is good for you because that means there's a standard way to interact with databases. In particular, the API talks about __Connection__ and __Cursor__ objects, which we'll see in the next section.

Next, interfaces (or adapters). Check [this page](https://wiki.python.org/moin/DatabaseInterfaces) for the
specifics on which library/adapter provides support for your database of choice. For instance, if you want to
use PostgreSQL, then you'll use _psycopg2_ for support. These interfaces implement the DB-API and cover the vendor-specific details needed for python to play nicely with the database.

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

For creates, updates, or deletes (anything that changes the database itself), _execute()_ does not actually do anything. Instead, we must commit the changes using the connection. This has several implications. First, all previous executes are bundled together as one transaction. Two, if we made a mistake before committing, we can rollback to the last commit via _conn.rollback()_. Third, until the transaction is complete, no other connection object can see what changes we've made (though other cursors from the same connection object can). 

## SQLAlchemy 

SQLAlchemy has two parts: the Core and ORM (object relational mapper). Take a look at the diagram below:
![SQLAlchemy Architecture](http://docs.sqlalchemy.org/en/rel_1_0/_images/sqla_arch_small.png)

### Engine

The Engine is an abstraction for interacting with the database. This is done by creating an Engine object. 
```python
engine = create_engine('dialect+driver://username:password@host:port/databasename')

conn = engine.connect()
result = conn.execute("SELECT * FROM Users")

for row in result:
    print(row)

result.close()
conn.close()
```
You pass in a _dialect_ (postgresql, mysql, etc), the driver for said dialect, and so on. This gives us a wrapper for one particular database. From here, we proceed as before. Notice that there is no Cursor object. Instead, _conn.execute()_ returns a _ResultProxy_ object which references a cursor, so we need to close it when we're done with our results. 

Transactions work a bit differently too, but the idea is the same. One way is to use a connection.
```python
with conn.begin() as trans:
   # Do some stuff

```
You can read the details [here](http://docs.sqlalchemy.org/en/latest/core/connections.html).

### Dialect and Connection Pools

To communicate with different databases (and deal with that driver stuff), SQLAlchemy uses a Dialect object. For databases that use [connection pools](https://en.wikipedia.org/wiki/Connection_pool), there's handling for that too.  



