Here you can learn about all the different ways you can change the setup configuration of EasyGA.

* [Size Parameters](https://github.com/danielwilczak101/EasyGA/wiki/Setup-Parameters#size-parameters)
  * [Size Parameters]()
  * [Generation or Fitness amount]()
  * [Selection Parameters]()
* [Gene, Chromosome Setup](https://github.com/danielwilczak101/EasyGA/wiki/Setup-Parameters#gene,-chromosome-setup)
  * [Set all genes with one function](https://github.com/danielwilczak101/EasyGA/wiki/Setup-Parameters#set-all-genes-with-one-function) 
  * [Set every gene differently](https://github.com/danielwilczak101/EasyGA/wiki/Setup-Parameters#set-every-gene-differently)
* [Fitness Function](https://github.com/danielwilczak101/EasyGA/wiki/Setup-Parameters#fitness-function)
* Evolve Function
* Setup changes

## Size Parameters
It's as easy as setting two parameters inside of EasyGA for size.
```Python
ga.chromosome_length = 5
ga.population_size = 5
```

## Generation or Fitness Amount
There are a couple of parameters that affect the generations and fitness.
```Python
ga.generation_goal = 100
ga.target_fitness_type = 'maximum'
```

## Selection Parameters
There are a couple of parameters that can affect the Selection process.
```Python
ga.parent_ratio = 0.1
ga.selection_probability = 0.95
```

## Gene, Chromosome Setup

### Set all genes with one function 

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
#### Output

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

### Set every gene differently
**THE CHROMOSOME_LENGTH MUST BE THE SAME AS CHROMOSOME INSTRUCTION OR IT WILL NOT WORK.**
Good thing we got that out of the way. But if you want to use this method to setup every gene in your chromosome then the ga.chromosome_length
must be set to the same size as the instructions you given in your function.

#### With functions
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
#### With lambdas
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

#### Output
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



