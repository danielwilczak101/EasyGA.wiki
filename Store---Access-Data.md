## Store and Access Data from local database
The default database used is in EasyGA is a SQLite3 database.

## Saving the genetic algorithm
All data is stored on a local database. The file is created when you first run your genetic algorithm. Every time the algorithm is ran it overwrites the file. To change the name of the file created. Just change the database_name attribute.

```Python
# Default file name
ga.database_name = 'database.db'
``` 


#### Automated
Saving to the local database is completely automated while using [ga.evolve()](https://github.com/danielwilczak101/EasyGA/wiki/Setup-and-Attributes#gaevolve) or [ga.evolve_generation() inside of ga.active](https://github.com/danielwilczak101/EasyGA/wiki/Setup-and-Attributes#while-gaactive)  to evolve the genetic algorithm.

## What does it save?
There are two major sections that EasyGA saves. This can be broken down into two tables in the EasyGA database.

**data :** Stores all the meta data of the running genetic algorithm. To see more detail see the [data table](https://github.com/danielwilczak101/EasyGA/wiki/Data-Table) page.

**config :** Stores all the configuration data the genetic algorithm was setup on. To see more detail see the [config table](https://github.com/danielwilczak101/EasyGA/wiki/Config-Table) page.



### Getting Data from the Database
EasyGA comes with some pre-built in functions that allow you to run SQL commands directly within the framework. This doesn't stop you from accessing the database.db file directly it just makes it easier.

There are two main functions to access using sql statements. For more information on the SQL language. [W3School](https://www.w3schools.com/sql/) is a good resource.

#### Direct SQL commands
```Python
# Return only one value
ga.database.query_one_item("SELECT COUNT(DISTINCT generation) FROM data;")
# Returns all the rows
ga.database.query_all("""SELECT * FROM data;""")
```

#### EasyGA built in functions
```Python
import EasyGA

# Create the genetic algorithm
ga = EasyGA.GA()

# Evolve the genetic algorithm
ga.evolve()

# Get the total number of generations ran
print(ga.database.get_total_generations())
# Get the highest fitness of each generation
print(ga.database.get_highest_chromosome())
# Get the lowest fitness of each generation
print(ga.database.get_lowest_chromosome())
# Get each generations total fitness sum from the database
print(ga.database.get_generation_total_fitness())
```

#### Output
```bash
15
[3.0, 3.0, 3.0, 3.0, 3.0, 3.0, 3.0, 4.0, 4.0, 4.0, 4.0, 4.0, 4.0, 4.0, 4.0]
[0.0, 0.0, 1.0, 1.0, 1.0, 1.0, 1.0, 3.0, 3.0, 3.0, 3.0, 3.0, 3.0, 3.0, 2.0]
[15.0, 18.0, 21.0, 23.0, 25.0, 26.0, 28.0, 31.0, 32.0, 34.0, 34.0, 34.0, 35.0, 36.0, 36.0]
```

#### Direct SQL Full Example
```Python
import EasyGA

# Create the genetic algorithm
ga = EasyGA.GA()

# Evolve the genetic algorithm
ga.evolve()

# Print generation and population
ga.print_generation()
ga.print_population()

data = ga.database.query_all("""SELECT * FROM data;""")
print(data)
```



### Manually Access Data
Talk about how you can open a terminal window and use sqlite3 command to access the database. 
