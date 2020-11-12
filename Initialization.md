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
ga.initialization_impl = EasyGA.Initialization_Methods.random_initialization
```
Code:
```python
def random_initialization(ga):
    """Takes the initialization inputs and
    - return a new population
      - filled with chromosomes
        - filled with genes
    """

    # Using the chromosome_impl to set every index inside of the chromosome
    if ga.chromosome_impl is not None:
        return ga.make_population([
                   ga.make_chromosome([
                       ga.make_gene(value)
                   for value in ga.chromosome_impl()])
               for i in range(ga.population_size)])

    # Using the gene_impl to set every gene to be the same
    elif ga.gene_impl is not None:
        return ga.make_population([
                   ga.make_chromosome([
                       ga.make_gene(ga.gene_impl())
                   for j in range(ga.chromosome_length)])
               for i in range(ga.population_size)])

    # Exit because no gene creation method specified
    else:
        print("You did not specify any initialization constraints.")
        return None
```

## Build your own
Explain how to build your own functions here.