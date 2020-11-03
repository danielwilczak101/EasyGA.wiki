## Use for Initialization
This is the method that the initial population is made from.

```python
ga.initialization_impl = EasyGA.Initialization_Methods.random_initialization
```

Example:
```python
import EasyGA
import random


# Create the Genetic algorithm
ga = EasyGA.GA()

# Initialization function.
ga.initialization_impl = EasyGA.Initialization_Methods.random_initialization

# Run Everything
ga.evolve()
```

## Code for Initialization
### Random Initialization
Takes the initialization inputs and choreographs them to output the type of population with the given parameters.
```python
self.initialization_impl = EasyGA.Initialization_Methods.random_initialization
```
Code:
```python
def random_initialization(ga):
        # Create the population object
        population = create_population()

        # Fill the population with chromosomes
        for i in range(ga.population_size):
            chromosome = create_chromosome()
            #Fill the Chromosome with genes
            for j in range(ga.chromosome_length):
                # Using the chromosome_impl to set every index inside of the chromosome
                if ga.chromosome_impl != None:
                    # Each chromosome location is specified with its own function
                    chromosome.add_gene(create_gene(ga.chromosome_impl(j)))
                    # Will break if chromosome_length != len(lists) in domain
                elif ga.gene_impl != None:
                    function = ga.gene_impl[0]
                    chromosome.add_gene(create_gene(function(*ga.gene_impl[1:])))
                else:
                    #Exit because either were not specified
                    print("You did not specify any initialization constraints.")
            population.add_chromosome(chromosome)
        return population
```

## Build your own
Explain how to build your own functions here.