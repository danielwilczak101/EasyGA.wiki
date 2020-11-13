## Use for Database
These functions are used to store data from the GA. The default database used is an SQLite3 database.

## Saving the genetic algorithm
Saving to the local database is completely automated while using **ga.evolve()** to evolve the genetic algorithm.

### What does it save?
There are two major sections that EasyGA saves. This can be broken down into two tables in the EasyGA database.

#### Tables
There are two main tables in EasyGA.

**data :** Stores all the meta data of the running genetic algorithm. To see more detail see the [data table](https://github.com/danielwilczak101/EasyGA/wiki/Data-Table) page.

**config :** Stores all the configuration data the genetic algorithm was setup on. To see more detail see the [config table](https://github.com/danielwilczak101/EasyGA/wiki/Config-Table) page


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



