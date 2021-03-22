## Size
There are 2 variables that control the size of the GA.
```Python
ga.chromosome_length   = 10           # Number of genes per chromosome
ga.population_size     = 10           # Number of chromosomes in the population
```
<img src="https://github.com/danielwilczak101/EasyGA/blob/media/images/c_length_p_size.jpg" width="900px">

## Termination Variables
There are 5 variables that affect the termination process.
```Python
ga.current_generation  = 0      # Number that represents the current generation
ga.current_fitness     = 0      # Number that represents the current fitness
ga.generation_goal     = 15     # Number of generations the GA will run to before terminating
ga.fitness_goal        = 9      # Target fitness the GA will run to before terminating
ga.tolerance_goal      = 1e-3   # Target tolerance the GA will run to before terminating
ga.target_fitness_type = 'max'  # Whether the ga should maximize or minimize the fitness
```

## Selection Variables
There are 3 variables that affect the selection process.
```Python
ga.parent_ratio          = 0.1   # Ratio of chromosomes selected (1.0 = 1 parent for every chromosome in pop.)
ga.selection_probability = 0.75  # Probability that the best selected chromosome will be selected as a parent
ga.tournament_size_ratio = 0.1   # Ratio of chromosomes that will be selected for tournament_selection
```

## Mutation Variables
There are 2 variables that affect the mutation process.
```Python
ga.chromosome_mutation_rate    = 0.15  # Rate at which chromosomes get mutated
ga.gene_mutation_rate          = 0.05  # Rate at which genes in mutated chromosomes are mutated
```

## Misc Variables
These attributes don't fall under any category but allow for some functionality inside of EasyGA
```Python
ga.update_fitness      = True         # boolean for whether the ga should update the fitness
ga.population          = None         # Starting population variable
```

## Full Example
From time to time, we like to show full examples. This allows you to copy and paste the full example and use it on your own system.

```Python
import EasyGA

# Create the genetic algorithm
ga = EasyGA.GA()

# Chnage the ga attributes
ga.chromosome_length   = 10
ga.population_size     = 5
ga.generation_goal     = 20

# Evolve the genetic algorithm
ga.evolve()

# Print the current generation and population
ga.print_generation()
ga.print_population()

```

#### Output

```bash
Current Generation 	: 20
Chromosome - 0 [5][3][2][4][5][10][5][1][5][6] / Fitness = 4
Chromosome - 1 [5][3][9][4][5][10][5][1][5][6] / Fitness = 4
Chromosome - 2 [5][5][4][3][2][4][4][7][5][6] / Fitness = 3
Chromosome - 3 [5][3][2][4][5][10][4][1][5][6] / Fitness = 3
Chromosome - 4 [5][3][4][3][2][4][5][7][5][6] / Fitness = 3
```