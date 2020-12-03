Here you can read about how we store the configuration data of the genetic algorithm data.

## Data stored:
All the data stored in the config table is basically all the variables that you can change using EasyGA.  
```bash
id ->>>> INTEGER PRIMARY KEY
chromosome_length 
population_size 
chromosome_impl 
gene_impl 
population 
target_fitness_type 
update_fitness 
parent_ratio 
selection_probability 
tournament_size_ratio 
current_generation 
current_fitness 
generation_goal 
fitness_goal 
tolerance_goal 
percent_converged 
chromosome_mutation_rate 
gene_mutation_rate 
initialization_impl 
fitness_function_impl 
make_population 
make_chromosome 
make_gene 
parent_selection_impl 
crossover_individual_impl 
crossover_population_impl 
survivor_selection_impl 
mutation_individual_impl 
mutation_population_impl 
termination_impl 
database 
database_name 
sql_create_data_structure 
graph
```

## Acessing stored config variables for past runs
```Python
PUT CODE TO SHOW USER HOW TO ACCESS CONFIG DATA
```

## Past runs
To see your past runs of your genetic algorithms. You can run a simple function that will give you a basic summery. This data comes from the config table.
```Python
import EasyGA

# Create the genetic algorithm
ga = EasyGA.GA()

# Prints out summery of past runs
ga.database.past_runs()
```

#### Output:
A summery of your past runs in the database.
```bash
  id    chromosome_length    population_size    generation_goal
----  -------------------  -----------------  -----------------
   1                   10                 10                 20
   2                   10                  5                 20
```

This is good because you can graph old runs that have been saved in the database. This functionality is built into the graph functions.

```Python
import EasyGA

# Create the genetic algorithm
ga = EasyGA.GA()

ga.graph.generation_total_fitness(1)
ga.graph.show()
```
The one represents the first one ran. If you don't put a number here it defaults to the most recent run id (aka the highest number).

![Config Example Graph](https://github.com/danielwilczak101/EasyGA/blob/media/images/config_example_graph.png)

