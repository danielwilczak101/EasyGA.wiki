## Use for Mutation
Mutation is broken down into population and individual methods.
```python
ga.mutation_population_impl = EasyGA.Mutation_Methods.Population.random_selection

ga.mutation_individual_impl = EasyGA.Mutation_Methods.Individual.whole_chromosome
ga.mutation_individual_impl = EasyGA.Mutation_Methods.Individual.single_gene
```
EasyGA has a few built-in implementations of these methods under ```Mutation_Methods```

## Population Methods
Mutation population methods are used to mutate the chromosomes of an entire population. They will call the ```mutation_individual_impl``` on the chromosomes in the population in order to generate the next generation.

Random Selection is one type of mutation population method. It selects random indexes in the population to mutate its genes.

Set ```ga.mutation_population_impl``` with ```Mutation_Methods.Population.random_selection```

```python
ga.mutation_population_impl = EasyGA.Mutation_Methods.Population.random_selection
```
Example:
```python
import EasyGA
import random

# Create the Genetic algorithm
ga = EasyGA.GA()

# Mutation Population method implementation
ga.mutation_population_impl = EasyGA.Mutation_Methods.Population.random_selection

# Run Everything
ga.evolve()

# Print the current population
ga.population.print_all()
```

## Individual Methods
Mutation individual methods are used to mutate the genes of one chromosome. They will replace a certain number of genes in a chromosome with a new, random value.

Whole Chromosome is one type of mutation individual method. It replaces every gene in the chromosome with a new random value.

Set ```ga.mutation_individual_impl``` with ```Mutation_Methods.Individual.whole_chromosome```

```python
ga.mutation_individual_impl = EasyGA.Mutation_Methods.Individual.whole_chromosome
```
Example:
```python
import EasyGA
import random

# Create the Genetic algorithm
ga = EasyGA.GA()

# Mutation individual method implementation
ga.mutation_individual_impl = EasyGA.Mutation_Methods.Individual.whole_chromosome

# Run Everything
ga.evolve()

# Print the current population
ga.population.print_all()
```