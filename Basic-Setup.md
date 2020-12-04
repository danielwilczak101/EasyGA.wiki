Here you can learn about all the different ways you can change basic setup configuration of EasyGA. 

# Attributes
## Size Variables

There are 2 variables that control the size of the GA.
```Python
ga.chromosome_length   = 10           # Number of genes per chromosome
ga.population_size     = 10           # Number of chromosomes in the population
```
<img src="https://github.com/danielwilczak101/EasyGA/blob/media/images/c_length_p_size.jpg" width="900px">

## Termination Variables
Termination variables are used to tell EasyGA when to stop evolving the algorithm.
```Python
ga.generation_goal     = 15    # Number of generations the GA will run to before terminating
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


# Gene / Chromosome Setup
To create the genes inside of a chromosome use **either** the [ga.gene_impl](https://github.com/danielwilczak101/EasyGA/wiki/Basic-Setup#gagene_impl) **or** [ga.chromosome_impl](https://github.com/danielwilczak101/EasyGA/wiki/Basic-Setup#gachromosome_impl).  **It is worth noting only one can be used at a time.**

## ga.gene_impl
ga.gene_impl is used if you want to set all the genes to the same range with one function. 

<img src="https://github.com/danielwilczak101/EasyGA/blob/media/images/gene_impl_new.jpg" width="900px">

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

#### The EasyGA default fitness function
The default fitness function for EasyGA is rather simple. Lets see if we can make the chromosome all 5's. For example the best chromosome would be: [5,5,5,5,5,5,5,5,5,5] which would give you a fitness of 10! 

```py
def is_it_5(chromosome):
        """A very simple case test function - If the chromosomes gene value is a 5 add one
         to the chromosomes overall fitness value."""
        # Overall fitness value
        fitness = 0
        # For each gene in the chromosome
        for gene in chromosome.gene_list:
            # Check if its value = 5
            if(gene.value == 5):
                # If its value is 5 then add one to
                # the overal fitness of the chromosome.
                fitness += 1
                
        return fitness
```
Full Example:
```py
# Create the Genetic algorithm
ga = EasyGA.GA()

def is_it_5(chromosome):
        """A very simple case test function - If the chromosomes gene value is a 5 add one
         to the chromosomes overall fitness value."""
        # Overall fitness value
        fitness = 0
        # For each gene in the chromosome
        for gene in chromosome.gene_list:
            # Check if its value = 5
            if(gene.value == 5):
                # If its value is 5 then add one to
                # the overal fitness of the chromosome.
                fitness += 1
                
        return fitness

ga.fitness_function_impl = is_it_5

ga.evolve()

# Print your default genetic algorithm
ga.print_generation()
ga.print_population()
```

Output
```bash
Current Generation: 15
Current population:
Chromosome - 0 [10][5][9][5][5][3][9][4][5][3] / Fitness = 4
Chromosome - 1 [10][5][9][5][5][3][9][4][5][3] / Fitness = 4
Chromosome - 2 [10][5][9][5][5][3][9][9][5][3] / Fitness = 4
Chromosome - 3 [10][5][9][5][5][3][9][4][5][3] / Fitness = 4
etc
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