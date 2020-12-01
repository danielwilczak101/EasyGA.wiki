In the advance setup we will go more into the options that you have using EasyGA.

# Attributes

There are 2 variables that control the size of the GA.
```Python
ga.chromosome_length   = 10           # Number of genes per chromosome
ga.population_size     = 10           # Number of chromosomes in the population
```

## Selection Variables
There are 3 variables that affect the selection process.
```Python
ga.parent_ratio          = 0.1   # Ratio of chromosomes selected (1.0 = 1 parent for every chromosome in pop.)
ga.selection_probability = 0.75  # Probability that the best selected chromosome will be selected as a parent
ga.tournament_size_ratio = 0.1   # Ratio of chromosomes that will be selected for tournament_selection
```

## Termination Variables
There are 5 variables that affect the termination process.
```Python
ga.current_generation  = 0     # Number that represents the current generation
ga.current_fitness     = 0     # Number that represents the current fitness
ga.generation_goal     = 15    # Number of generations the GA will run to before terminating
ga.fitness_goal        = 9     # Target fitness the GA will run to before terminating
ga.tolerance_goal      = 1e-3  # Target tolerance the GA will run to before terminating
ga.target_fitness_type = 'maximum'  # Whether the ga should maximize or minimize the fitness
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

# Fitness Function
You can easily change the fitness function to any function you want. A list of [example fitness functions](https://github.com/danielwilczak101/EasyGA/wiki/Fitness-Function-Examples) can be found on the example fitness functions page. To define a user fitness function:

```python
def user_def_fitness(chromosome):
    pass
```
Then set the ga.fitness_impl to your function:

```python
ga.fitness_function_impl = user_def_fitness
```

### Target Fitness Type
EasyGA can either minimize or maximize the fitness depending on the target fitness type.

If the fitness is to be minimized, then set it using any of the following:

```python
ga.target_fitness_type = 'min'
ga.target_fitness_type = 'minimise'
ga.target_fitness_type = 'minimize'
```

If the fitness is to be maximized, which is also the default setting, then use any of the following:

```python
ga.target_fitness_type = 'max'
ga.target_fitness_type = 'maximise'
ga.target_fitness_type = 'maximize'
```

# Ways to Run your Genetic Algorithm
## ga.evolve()
ga.evolve is the the easiest method to run the full genetic algorithm from start to the termination point. Of course this example only runs the default GA attributes so if you want to change them check out the [attributes section](https://github.com/danielwilczak101/EasyGA/wiki/Setup-and-Attributes#attributes).
```Python
import EasyGA

# Create the Genetic algorithm
ga = EasyGA.GA()

# Evolve the whole genetic algorithm until termination has been reached
ga.evolve()

# Print out the current generation and the population
ga.print_generation()
ga.print_population()
```
#### Output
```bash
Current Generation      : 15
Current population:
Chromosome - 0 [7][4][4][5][3][5][5][8][3][7] / Fitness = 3
Chromosome - 1 [7][4][4][5][3][5][5][8][3][7] / Fitness = 3
Chromosome - 2 [7][4][4][5][3][5][5][8][3][7] / Fitness = 3
Chromosome - 3 [7][4][4][5][3][5][5][8][3][7] / Fitness = 3
Chromosome - 4 [7][2][4][5][3][5][5][8][3][7] / Fitness = 3
Chromosome - 5 [7][2][4][5][3][5][5][8][3][7] / Fitness = 3
Chromosome - 6 [5][8][8][6][10][10][5][7][2][7] / Fitness = 2
Chromosome - 7 [5][8][8][6][10][10][5][7][2][7] / Fitness = 2
Chromosome - 8 [5][8][8][6][10][10][5][7][2][7] / Fitness = 2
Chromosome - 9 [7][2][8][10][3][5][5][8][1][7] / Fitness = 2
```

## while ga.active():
While ga.active() allows a user to not run the entire genetic algorithm at once but step by step and print or change anything within the termination window.

```Python
import EasyGA

# Create the Genetic algorithm
ga = EasyGA.GA()

while ga.active():
    # Evolve only a certain number of generations
    ga.evolve_generation(5)
    # Print the current generation
    ga.print_generation()
    # Print the best chromosome from that generations population
    ga.print_best()
    # If you want to show each population
    #ga.print_population()
    # To divide the print to make it easier to look at
    print('-'*75)
```
#### Output
```bash
Current Generation 	: 5
Best Chromosome 	: [7][6][5][1][7][5][2][5][7][7]
Best Fitness    	: 3
---------------------------------------------------------------------------
Current Generation 	: 10
Best Chromosome 	: [7][6][5][1][7][5][2][5][2][7]
Best Fitness    	: 3
---------------------------------------------------------------------------
Current Generation 	: 15
Best Chromosome 	: [7][6][5][2][7][5][2][5][7][5]
Best Fitness    	: 4
---------------------------------------------------------------------------
```

# Ways to Print
Functions that allow you to print the different parts of the population, chromosome, gene and different parameters like size, current generation etc.

```Python
ga.print_generation()  # Print the current generation
ga.print_best()        # Print the best chromosome in the population
ga.print_population()  # Print the current population
```