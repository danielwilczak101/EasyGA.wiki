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



