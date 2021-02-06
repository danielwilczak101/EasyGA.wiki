If the fitness is to be minimized, then set it using the following:

```python
ga.target_fitness_type = 'min'
```

#### Fitness function
The goal of this example fitness function is to get all the genes to the smallest number. The best case scenario would be to get a chromosome with [0,0,0,0,0,0,0,0,0,0] which would have a fitness of zero.
```py
def user_def_fitness(chromosome):
    """The sum of the gene values. Take each gene value
     and add it to the chromosomes overall fitness."""

    fitness = 0
    
    # For each gene in the chromosome
    for gene in chromosome:
        
        # Add the genes value to the overall fitness
        fitness += gene.value

    return fitness
```
#### Full Example
```py
import EasyGA
import random

# Create the Genetic algorithm
ga = EasyGA.GA()

# Create 25 chromosomes each with 10 genes and 200 generations
ga.population_size = 25
ga.chromosome_length = 10
ga.generation_goal = 200

# Create random genes from 0 to 10
ga.gene_impl = lambda: random.randint(0, 10)

# Make the package minimize the fitness
ga.target_fitness_type = 'min'

def user_def_fitness(chromosome):
    """"The sum of the gene values. Take each gene value
     and add it to the chromosomes overall fitness."""

    fitness = 0

    for gene in chromosome:
        fitness += gene.value

    return fitness

ga.fitness_function_impl = user_def_fitness


ga.evolve()

# Print your default genetic algorithm
ga.print_generation()
ga.print_population()
```
Output
```bash
Current Generation: 200
Current population:
Chromosome - 0 [0][0][0][0][0][0][0][0][0][0] / Fitness = 0
Chromosome - 1 [0][0][0][0][0][0][0][0][0][0] / Fitness = 0
Chromosome - 2 [0][0][0][0][0][0][0][0][0][0] / Fitness = 0
etc
```

# Build your own fitness function
You can easily change the fitness function to any function you want. A list of [example fitness functions](https://github.com/danielwilczak101/EasyGA/wiki/Fitness-Function-Examples) can be found on the example fitness functions page. To define a user fitness function:

```python
def user_def_fitness(chromosome):
    pass
```

Then set the ga.fitness_impl to your function:

```python
ga.fitness_function_impl = user_def_fitness
```

## Next Steps
  
See the different things you can do with your ga [Ways to Print](https://github.com/danielwilczak101/EasyGA/wiki/Ways-to-Print), [Ways to Run](https://github.com/danielwilczak101/EasyGA/wiki/Ways-to-Run) and [Graph Data](https://github.com/danielwilczak101/EasyGA/wiki/Graph-Data)  

