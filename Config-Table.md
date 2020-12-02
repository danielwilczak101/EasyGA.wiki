Here you can read about how we store the configuration data of the genetic algorithm data.

## Past runs
To see your past runs of your genetic algorithms. You can run a simple function that will give you a basic summery.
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

## Data stored:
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

