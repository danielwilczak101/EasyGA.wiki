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

#### Manually saving to the database
Talk about how to save using ga.active() and ga.save_population()
```Python
# Need example here using

while ga.active():
STUFF NEEDS TO GO HERE
# Save the population to the database
ga.save_population()
```

## What does it save?
There are two major sections that EasyGA saves. This can be broken down into two tables in the EasyGA database.

**data :** Stores all the meta data of the running genetic algorithm. To see more detail see the [data table](https://github.com/danielwilczak101/EasyGA/wiki/Data-Table) page.

**config :** Stores all the configuration data the genetic algorithm was setup on. To see more detail see the [config table](https://github.com/danielwilczak101/EasyGA/wiki/Config-Table) page.



### Getting Data from the Database

STILL NEED TO FIX THE CHROMOSOME INPUT IN THE DATABASE

### Manually Access Data
Talk about how you can open a terminal window and use sqlite3 command to access the database. 
