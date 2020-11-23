Here you can learn about all the different ways you can change the setup configuration of EasyGA. 

# Attributes
## Initialization Variables

There are 2 variables that control the size of the GA.
```Python
ga.chromosome_length   = 10           # Number of genes per chromosome
ga.population_size     = 10           # Number of chromosomes per gene
```
<img src="https://github.com/danielwilczak101/EasyGA/blob/media/images/c_length_p_size.jpg" width="900px">

To create the genes inside of a chromosome use **either** the [ga.gene_impl](https://github.com/danielwilczak101/EasyGA/wiki/Setup-and-Attributes#gagene_impl) **or** [ga.chromosome_impl](https://github.com/danielwilczak101/EasyGA/wiki/Setup-and-Attributes#gachromosome_impl). For examples of how to use chromosome or gene implementation look at the [gene/chromosome setup](https://github.com/danielwilczak101/EasyGA/wiki/Setup-and-Attributes#gene--chromosome-setup). **It is worth noting only one can be used at a time.**

```Python
ga.chromosome_impl     = None         # Used if each gene contains different data types or ranges
ga.gene_impl           = lambda: random.randint(1, 10)  # Each gene contains the same data types and range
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

# Gene / Chromosome Setup
Here you can find how to set the genes using either ga.gene_impl or ga.chromosome_impl

## ga.gene_impl
ga.gene_impl is used if you want to set all the genes to the same range with one function. 

<img src="https://github.com/danielwilczak101/EasyGA/blob/media/images/gene_impl.jpg" width="900px">

Here is an example that all genes with random integers between 1,10. 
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

# Print out the current population
ga.print_population()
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

Using the random.randint function is built into the standard python library. EasyGA can accept any type of function. There is a lot of different types of functions but here are some commonly used functions. [A full list can be found here](https://www.w3schools.com/python/module_random.asp).

```Python
ga.gene_impl = lambda: random.randint(1, 10) # For random integers
ga.gene_impl = lambda: random.uniform(1, 10) # For random floats
ga.gene_impl = lambda: random.choice(["up","down","left","right"]) # Picking randomly from list
```

## ga.chromosome_impl:
ga.chromosome_impl is used if you want to set each gene to a different range. 
<img src="https://github.com/danielwilczak101/EasyGA/blob/media/images/chromosome_impl.jpg" width="900px">

One thing to specify is that **the chromosome_length must be the same as chromosome instruction or it will not work.**

#### Using lambdas
If the user is familiar with lambdas, they may also be used.
```python
import EasyGA
import random
# Create the Genetic algorithm
ga = EasyGA.GA()

ga.chromosome_length = 3
ga.generation_goal = 0

# If the user wants to construct whole chromosomes
# simultaneously, or not all genes are created the
# same way.
ga.chromosome_impl = lambda: [
    random.randrange(1,100),
    random.uniform(10,5),
    random.choice(["up","down"])
]

ga.evolve()

# Print out the current population
ga.print_population()
```

#### Using functions
Chromosomes can be created using functions quite easily.
```python
import EasyGA
import random
# Create the Genetic algorithm
ga = EasyGA.GA()

ga.chromosome_length = 3
ga.generation_goal = 0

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

ga.evolve()

# Print out the current population
ga.print_population()
```


### Output
```bash
Current population:
Chromosome - 0 [49][9.500000665533763][up] / Fitness = 0
Chromosome - 1 [50][7.367734655276749][down] / Fitness = 0
Chromosome - 2 [39][8.602711219698001][down] / Fitness = 0
Chromosome - 3 [19][8.503058596284955][down] / Fitness = 0
Chromosome - 4 [16][9.62605366279468][up] / Fitness = 0
Chromosome - 5 [93][5.68751532740186][down] / Fitness = 0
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