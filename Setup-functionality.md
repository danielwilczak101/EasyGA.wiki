## Example
Here is an example that optimizes the number of "up"s in a chromosome

```python
import EasyGA
import random

# Create the Genetic algorithm
ga = EasyGA.GA()

def user_create_chromosome():
    chromosome = [
        random.choice("up", "down", "left", "right"),
	random.choice("up", "down", "left", "right"),
	random.choice("up", "down", "left", "right"),
	random.choice("up", "down", "left", "right"),
	random.choice("up", "down", "left", "right")
    ]
    return chromosome

def user_def_fitness(self, chromosome):
        # For every gene in chromosome
        for i in range(len(chromosome.genes)):
            # If the gene has an "up" then add one to the fitness
            # Example -> Chromosome = [up],[down],[left],[up],[up] then fitness = 3
            if (chromosome.genes[i].get_value == "up"):
                # Add to the genes fitness
                chromosome.genes[i].fitness += 1
                # Add to the chromosomes fitness
                chromosome.fitness += 1
        return chromosome.fitness

ga.generations = 10
ga.population_size = 10
ga.chromosome_length = 5
ga.chromosome_impl = user_create_chromosome
ga.fitness_impl = user_def_fitness

population = ga.make_population()

for i in range(ga.population_size):
	chromosome = ga.chromosome_impl()
	population.add_chromosome(chromosome)
	
ga.evolve()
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
## Editing Parameters
Also there are plenty of other parameters in EasyGA that can be altered for additional functionality:

```python
ga.chromosome_impl
ga.gene_impl
ga.generations
ga.chromosome_length
ga.population_size
ga.mutation_rate
ga.self_initialization_impl
```

## Chromosome Domain
You can specify a specific and different gene domain for each gene in a chromosome by creating a user function and assigning it to the ga.chromosome_impl:

```python
def user_create_chromosome():
    """User creates an entire chromosome"""
    chromosome = [
        random.randrange(1,100),
        random.uniform(10,5),
        random.choice(["up","down"])
    ]
    return chromosome

ga.chromosome_impl = user_create_chromosome
```
You can also specify a general domain for every gene in a chromosome:

```python
ga.gene = [random.randrange, 1, 100]

# OR

ga.gene = [random.choice, 22, "up", "down"]
```