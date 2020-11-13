## Store and Access Data from local database
These functions are used to store data from the GA. The default database used is an SQLite3 database.

## Saving the genetic algorithm

#### Automated
Saving to the local database is completely automated while using **ga.evolve()** to evolve the genetic algorithm.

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


