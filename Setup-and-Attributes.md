All the changeable attributes belong to the class "Attributes" under "termination_point". Here you can learn about all the different ways you can change the setup configuration of EasyGA. 

* [Attributes](https://github.com/danielwilczak101/EasyGA/wiki/Setup-and-Attributes#attributes)
  * [Initialization Variables](https://github.com/danielwilczak101/EasyGA/wiki/Setup-and-Attributes#initialization-variables)
  * [Selection Variables](https://github.com/danielwilczak101/EasyGA/wiki/Setup-and-Attributes#selection-variables)
  * [Termination Variables](https://github.com/danielwilczak101/EasyGA/wiki/Setup-and-Attributes#termination-variables)
  * [Mutation Variables](https://github.com/danielwilczak101/EasyGA/wiki/Setup-and-Attributes#mutation-variables)
* [Implementation Structure](https://github.com/danielwilczak101/EasyGA/wiki/Setup-and-Attributes#implementation-structure)
  * [Setup Structure](https://github.com/danielwilczak101/EasyGA/wiki/Setup-and-Attributes#setup-structure)
  * [Genetic Algorithm Structure](https://github.com/danielwilczak101/EasyGA/wiki/Setup-and-Attributes#genetic-algorithm-structure)
* [Gene / Chromosome Setup](https://github.com/danielwilczak101/EasyGA/wiki/Setup-and-Attributes#gene--chromosome-setup)
  * [Set all genes with one function](https://github.com/danielwilczak101/EasyGA/wiki/Setup-and-Attributes#set-all-genes-with-the-same-data-typerange) 
  * [Set every gene differently](https://github.com/danielwilczak101/EasyGA/wiki/Setup-and-Attributes#set-all-genes-with-different-data-typesranges)
* [Fitness Function](https://github.com/danielwilczak101/EasyGA/wiki/Setup-and-Attributes#fitness-function)
  * [Target Fitness Type](https://github.com/danielwilczak101/EasyGA/wiki/Setup-and-Attributes#target-fitness-type)

# Attributes
## Initialization Variables
<img src="https://github.com/danielwilczak101/EasyGA/blob/master/images/initilization_attributes.jpg" width="900px">
There are 4 variables that control the initialization of the GA. For example of how to use chromosome or gene implantation look at the

 [gene/chromosome Setup](https://github.com/danielwilczak101/EasyGA/wiki/Setup-and-Attributes#gene--chromosome-setup) .

[A full list can be found here](https://www.w3schools.com/python/module_random.asp)

```Python
ga.chromosome_length   = 10           # Number of genes per chromosome
ga.population_size     = 10           # Number of chromosomes per gene
ga.chromosome_impl     = None         # Used if each gene contains different data types or ranges
ga.gene_impl           = lambda: random.randint(1, 10)  # Each gene contains the same data types and range
```

## Selection Variables
There are 3 variables that affect the selection process.
```Python
ga.parent_ratio          = 0.1   # Ratio of chromosomes to be selected (1.0 = 1 parent for every chromosome in pop.)
ga.selection_probability = 0.75  # Probability that a selected chromosome will be added to the next generation
ga.tournament_size_ratio = 0.1   # Ratio of chromosomes that will be selected for tournament_selection
```

## Termination Variables
There are 4 variables that affect the termination process.
```Python
ga.current_generation = 0    # Number that represents the current generation
ga.current_fitness    = 0    # Number that represents the current fitness
ga.generation_goal    = 15   # Number of generations the GA will run to before terminating
ga.fitness_goal       = 9    # Target fitness the GA will run to before terminating
ga.target_fitness_type = 'maximum'    # Whether the ga should maximize or minimize the fitness
```

## Mutation Variables
There is 1 variable that affects the mutation process.
```Python
ga.mutation_rate = 0.10      # Ratio of genes that will be mutated each generation
```

## Misc Variables
These attributes don't fall under any category but allow fro some functionality inside of EasyGA
```Python
ga.update_fitness      = True         # boolean for whether the ga should update the fitness
ga.population          = None         # Starting population variable
```

# Gene / Chromosome Setup

## Set all genes with the same data type/range 

Here is an example that all genes are random integers between 1,10. 

```python
import EasyGA
import random

# Create the Genetic algorithm
ga = EasyGA.GA()

ga.population_size = 3
ga.chromosome_length = 5
ga.generation_goal =  5
ga.gene_impl = lambda: random.randint(1, 10)

ga.evolve()

ga.population.print_all()
```
### Output

```bash
Current population:
Chromosome - 0 [10][1][9][5][5] / Fitness = None
Chromosome - 1 [7][9][4][10][4] / Fitness = None
Chromosome - 2 [1][3][4][5][3] / Fitness = None
Chromosome - 3 [10][10][5][5][2] / Fitness = None
Chromosome - 4 [2][8][2][3][1] / Fitness = None
```

Using the random.randint function that is built into the random library that comes installed with EasyGA. There is a lot of different types of functions but here are some commonly used functions. [A full list can be found here](https://www.w3schools.com/python/module_random.asp).

```Python
ga.gene_impl = lambda: random.randint(1, 10) # For random integers
ga.gene_impl = lambda: random.uniform(1, 10) # For random floats
ga.gene_impl = lambda: random.choice(["up","down","left","right"]) # Picking randomly from list
```

## Set all genes with different data types/ranges
One thing to specify is that **the chromosome_length must be the same as chromosome instruction or it will not work.**
If you want to use this method to set up every gene in your chromosome, then the ga.chromosome_length
must be set to the same size as the instructions you give in your function.

### With functions
Chromosomes can be created using functions quite easily.
```python
import EasyGA
import random
# Create the Genetic algorithm
ga = EasyGA.GA()

ga.chromosome_length = 3

def user_chromosome_function():
    """Return a list of data representing a chromosome"""
    chromosome_data = [
        # Gene instructions set here
        random.randrange(1,100),
        random.uniform(10,5),
        random.choice(["up","down"])
    ]
    return chromosome_data

# If the user wants to construct whole chromosomes
# simultaneously, or not all genes are created the
# same way.
ga.chromosome_impl = user_chromosome_function

ga.eveolve()

ga.population.print_all()
```
### With lambdas
If the user is familiar with lambdas, they may also be used.
```python
import EasyGA
import random
# Create the Genetic algorithm
ga = EasyGA.GA()

ga.chromosome_length = 3

# If the user wants to construct whole chromosomes
# simultaneously, or not all genes are created the
# same way.
ga.chromosome_impl = lambda: [
    random.randrange(1,100),
    random.uniform(10,5),
    random.choice(["up","down"])
]

ga.eveolve()

ga.population.print_all()
```

### Output
```bash
Current population:
Chromosome - 0 [85][7.632493478662621][down] / Fitness = None
Chromosome - 1 [8][9.905464668334629][up] / Fitness = None
Chromosome - 2 [81][8.435680849828561][down] / Fitness = None
Chromosome - 3 [38][9.202502253247028][up] / Fitness = None
Chromosome - 4 [84][9.879736238497566][up] / Fitness = None
```


## Fitness Function
You can easily change the fitness function to any function you want, just define a user function:

```python
def user_def_fitness(chromosome):
    pass
```
Then set the ga.fitness_impl to your function:

```python
ga.fitness_impl = user_def_fitness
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

# Implementation Structure
## Setup Structure

## Genetic Algorithm Structure
