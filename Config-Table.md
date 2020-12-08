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

### Acessing stored config variables for past runs
```Python
import EasyGA

# Create the genetic algorithm
ga = EasyGA.GA()

# Evolve the genetic algorithm
ga.evolve()

# Return all the id's (run id numbers)
print(ga.database.query_one_item("SELECT COUNT(DISTINCT id) FROM config;"))
# Return the id, chromosome length, population size and generation goal for each run in the config table
print(ga.database.query_all("SELECT id,chromosome_length,population_size,generation_goal FROM config;"))
```
#### Output:
```bash
6
[(1, '10', '75', '200'),
 (2, '10', '75', '200'),
 (3, '10', '10', '100'), 
 (4, '10', '10', '100'),
 (5, '10', '10', '100'),
 (6, '10', '10', '100')]
```

