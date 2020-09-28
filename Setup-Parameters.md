EXPLAIN WHAT THIS PAGE IS ALL ABOUT HERE
* Size Parameters
* Gene,Chromosome Setup
  * Set all genes with one function 
  * Set every gene differently
* Fitness Function
* Evolve Function
* Setup changes

### Size Parameters
Its as easy as setting two parameters inside of EasyGA for size.
```Python
ga.chromosome_length = 5
ga.population_size = 5
```

### Gene,Chromosome Setup

#### Set all genes with one function 

Here is an example that all genes are random integers between 1,10. 

```python
import EasyGA
import random

# Create the Genetic algorithm
ga = EasyGA.GA()

ga.population_size = 5
ga.chromosome_length = 5
ga.gene_impl = [random.randint,1,10]

ga.initialize_population()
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

Using the random.randint function that is built into the random library that comes installed with EasyGA if you didnt have it already. There is alot of different types of functions but here are some commonly used functions. A full list can be found [here](https://www.w3schools.com/python/module_random.asp)

```Python
[random.randint,1,10] # For random integers
[random.uniform,1.0,10.0] # For random floats
[random.choice,["up","down","left","right"]] # Picking randomly from list
```


### Fitness Function
You can easily change the fitness function to any function you want, just define a user function:

```python
def user_def_fitness(chromosome):
    pass
```
Then set the ga.fitness_impl to your function:

```python
ga.fitness_impl = user_def_fitness
```

## Chromosome Implementation
You can specify a specific and different gene domain for each gene in a chromosome by creating a user function and assigning it to the ga.chromosome_impl:

```python
def user_gene_domain(gene_index):
    """Each gene index is assosiated to its index in the chromosome"""
    chromosome = [
    random.randrange(1,100),
    random.uniform(10,5),
    random.choice(["up","down"])
    ]
    return chromosome[gene_index]

ga.chromosome_impl = user_create_chromosome
```
You can also specify a general domain for every gene in a chromosome:

```python
ga.gene_impl = [random.randrange, 1, 100]

# OR

ga.gene_impl = [random.choice,["up","down"]]
```

## Editing Parameters
Also there are plenty of other parameters in EasyGA that can be altered for additional functionality:

```python
ga.gene_impl
ga.generations
ga.chromosome_length
ga.population_size
ga.mutation_rate
```