## Use for Database
These functions are used to store data from the GA for more than 1 generation. The default database used is an SQLite3 database.

### Saving the genetic algorithm
Saving to the local database is completely automated while using **ga.evolve()** to evolve the genetic algorithm.

#### What does it save?
There are two major sections that EasyGA saves. This can be broken down into two tables in the EasyGA database.

**Table 1: data**
Table one stores the running genetic algorithm. Its columns or specific data is stores is:
```bash
id
generation
fitness
chromosome
```

Each one of these we should go into detail about.

STILL NEED TO FIX THE CHROMOSOME INPUT IN THE DATABASE


#### Manually saving to the database

### Getting Data from the Database

#### Using Built-In Methods
Function names

Example
```Python

```

Example
```Python

```

#### Using SQL Queries



