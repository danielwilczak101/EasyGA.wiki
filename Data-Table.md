Here you can see how the data table is structured and used when saving your genetic algorithm

## Structure:
The data table is made up over 4 columns that store all the running data of the genetic algorithm
```bash
id
config_id
generation
fitness
chromosome
```

* **id :** Auto incremented key that is used to identify that specific row.
* **config_id :** The config id that was to setup the genetic algorithm. 
* **generation :** The generation that the chromosome was ran on. 
* **fitness :** The fitness of the chromosome. 
* **chromosome :** The chromosome stored as a string. Ex : [1,1,1]. 

## Examples of use
Here are some examples of getting this data from the data table inside of the database.

### Getting all the data from the first generation
```Python
python coded here
```

#### Output
```bash
output goes here
```