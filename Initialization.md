
<img height="300px" align="left" src="https://github.com/danielwilczak101/EasyGA/blob/media/images/initilization_1.png" />

Initialization is the process of generating a new population based on attributes that can be specified in the code.

* [Use for Initialization](https://github.com/danielwilczak101/EasyGA/wiki/Initialization#use-for-initialization). 
* [Code for Initialization](https://github.com/danielwilczak101/EasyGA/wiki/Initialization#code-for-initialization). 
* [Methods](https://github.com/danielwilczak101/EasyGA/wiki/Initialization#methods). 
* [Build your own](https://github.com/danielwilczak101/EasyGA/wiki/Initialization#build-your-own). 

<br />
<br />
<br />
<br />
<br />


## Use for Initialization
This is the method that the initial population is made from.

```python
import EasyGA

# Create the Genetic algorithm.
ga = EasyGA.GA()

# Built-in decorators for implementing custom initialization:
#@EasyGA.Initialization_Methods._chromosomes_to_population
#@EasyGA.Initialization_Methods._genes_to_chromosome
#@EasyGA.Initialization_Methods._values_to_genes

# Built-in initialization implementations:
ga.initialization_impl = EasyGA.Initialization_Methods.random_initialization  # Default

# Run everything.
ga.evolve()
```

## Code for Initialization

### Decorators
Decorators make it easier to write initialization methods. EasyGA comes with several built-in decorators.

#### Chromosomes to Population
Changes a method producing chromosomes to a method producing a population from a list of chromosomes.
```python
@EasyGA.Initialization_Methods._chromosomes_to_population
```
Code:
```python
def _chromosomes_to_population(initialize):
    """Makes a population from chromosomes."""
    return lambda ga:\
        ga.make_population(
            [
                initialize(ga)
                for _
                in range(ga.population_size)
            ]
        )
```

#### Genes to Chromosome
Changes a method producing a collection of genes to a method producing a single chromosome.
```python
@EasyGA.Initialization_Methods._genes_to_chromosome
```
Code:
```python
def _genes_to_chromosome(initialize):
    """Converts a collection of genes to a chromosome."""
    return lambda ga:\
        ga.make_chromosome(
            list(initialize(ga))
        )
```

#### Values to Genes
Changes a method producing a collection of values to a method producing a collection of genes (using generators to avoid taking up memory).
```python
@EasyGA.Initialization_Methods._values_to_genes
```
Code:
```python
def _values_to_genes(initialize):
    """Converts a collection of values to genes."""
    return lambda ga:\
        (
            ga.make_gene(value)
            for value
            in initialize(ga)
        )
```

### Methods

#### Random Initialization
Using the given initialization method (gene or chromosome), returns the gene values of a chromosome one-by-one. Uses the above decorators to convert to a population.
```python
ga.initialization_impl = EasyGA.Initialization_Methods.random_initialization
```
Code:
```python
@_chromosomes_to_population
@_genes_to_chromosome
@_values_to_genes
def random_initialization(ga):
    """Takes the initialization inputs and returns a collection of values.
    Method decorators convert them to a GA population object.
    """

    # Using the chromosome_impl to set every index inside of the chromosome
    if ga.chromosome_impl is not None:
        for value in ga.chromosome_impl():
            yield value

    # Using the gene_impl to set every gene to be the same
    elif ga.gene_impl is not None:
        for _ in range(ga.chromosome_length):
            yield ga.gene_impl()

    # Exit because no gene creation method specified
    else:
        raise Exception("Did not specify any initialization constraints.")
```

## Build your own

There are times when one may desire a more specific initialization of the population, perhaps because a rough estimate of the solution to the problem is known beforehand. There are two main ways to change the initialization of the population without changing the chromosomes possible.

1. Write your own `initialization_impl`. (Recommended)
2. Set `ga.population`. (Not recommended unless restoring a population from the database)

The built-in decorators allow for easy conversion from values to a full population. To write your own initialization method, return a collection of values or yield the values one at a time. Then use the built-in decorators for automatic conversion.

Example:

A problem may require chromosomes with 5 genes made of random floats from 0 to 10, but some estimates for a good chromosome are already known. Each gene is then setup accordingly.
```python
import random
import EasyGA

# Create the Genetic algorithm.
ga = EasyGA.GA()

# Custom implementation of the initialization method.
@EasyGA.Initialization_Methods._chromosomes_to_population
@EasyGA.Initialization_Methods._genes_to_chromosome
@EasyGA.Initialization_Methods._values_to_genes
def initialization_impl():
    yield random.uniform(0, 3)
    yield random.uniform(6, 8)
    yield random.uniform(5, 7)
    yield random.uniform(3, 6)
    yield random.uniform(1, 2)

# Setting the initialization method.
ga.initialization_impl = initialization_impl

# Run everything.
ga.evolve()
```
