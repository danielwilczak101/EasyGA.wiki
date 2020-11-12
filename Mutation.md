## Use for Mutation
Mutation is broken down into population and individual methods.
```python
ga.mutation_population_impl = EasyGA.Mutation_Methods.Population.random_selection
ga.mutation_population_impl = EasyGA.Mutation_Methods.Population.random_selection_then_cross

ga.mutation_individual_impl = EasyGA.Mutation_Methods.Individual.individual_genes
ga.mutation_individual_impl = EasyGA.Mutation_Methods.Individual.Permutation.swap_genes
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

Random Selection then Cross is another type of mutation population method. It selects random indexes in the population to mutate its genes, and then self-crosses with the original. This improves the chances that the new chromosome is good if it was before

Set ```ga.mutation_population_impl``` with ```Mutation_Methods.Population.random_selection_then_cross```

```python
ga.mutation_population_impl = EasyGA.Mutation_Methods.Population.random_selection_then_cross
```
Example:
```python
import EasyGA
import random

# Create the Genetic algorithm
ga = EasyGA.GA()

# Mutation Population method implementation
ga.mutation_population_impl = EasyGA.Mutation_Methods.Population.random_selection_then_cross

# Run Everything
ga.evolve()

# Print the current population
ga.population.print_all()
```

## Individual Methods
Mutation individual methods are used to mutate the genes of one chromosome. They will replace a certain number of genes in a chromosome with a new, random value.

Individual Genes is one type of mutation individual method. It replaces genes in the chromosome with a new random value.

Set ```ga.mutation_individual_impl``` with ```Mutation_Methods.Individual.individual_genes```

```python
ga.mutation_individual_impl = EasyGA.Mutation_Methods.Individual.individual_genes
```
Example:
```python
import EasyGA
import random

# Create the Genetic algorithm
ga = EasyGA.GA()

# Mutation individual method implementation
ga.mutation_individual_impl = EasyGA.Mutation_Methods.Individual.individual_genes

# Run Everything
ga.evolve()

# Print the current population
ga.population.print_all()
```

Swap Genes is a Permutation type of mutation individual method. It swaps genes in the chromosome.

Set ```ga.mutation_individual_impl``` with ```Mutation_Methods.Individual.Permutation.swap_genes```

```python
ga.mutation_individual_impl = EasyGA.Mutation_Methods.Individual.Permutation.swap_genes
```
Example:
```python
import EasyGA
import random

# Create the Genetic algorithm
ga = EasyGA.GA()

# Mutation individual method implementation
ga.mutation_individual_impl = EasyGA.Mutation_Methods.Individual.Permutation.swap_genes

# Run Everything
ga.evolve()

# Print the current population
ga.population.print_all()
```

## Code for Mutation Methods

### Imports
The following imports from the standard library are used:
```python
import random
from math import ceil
```

### Population Methods
Random Selection loops until enough mutations occur. Each time, looping through the population and randomly selecting chromosomes to mutate.
```python
def random_selection(ga):
    """Selects random chromosomes"""

    # Loop until enough mutations occur
    for n in range(ceil(ga.population.size()*ga.chromosome_mutation_rate)):
        index = random.randint(0, ga.population.size()-1)
        ga.population.set_chromosome(ga.mutation_individual_impl(ga, ga.population.get_chromosome(index)), index)
```

Random Selection then Cross loops until enough mutations occur. Each time, looping through the population and randomly selecting chromosomes to mutate and then cross.
```python
def random_selection_then_cross(ga):
    """Selects random chromosomes and self-crosses with parent"""

    # Loop until enough mutations occur
    for n in range(ceil(ga.population.size()*ga.chromosome_mutation_rate)):
        index = random.randint(0, ga.population.size()-1)
        chromosome = ga.population.get_chromosome(index)

        ga.population.set_chromosome(
            ga.crossover_individual_impl(ga, chromosome, ga.mutation_individual_impl(ga, chromosome)),
            index
        )
```

### Individual Methods
Individual genes creates a copy of the chromosome and then loops through until enough genes are mutated.
```python
def individual_genes(ga, old_chromosome):
    """Mutates a random gene in the chromosome and resets the fitness."""
    chromosome = ga.make_chromosome(old_chromosome.get_gene_list())

    # Loops until enough mutations occur
    for n in range(ceil(chromosome.size()*ga.gene_mutation_rate)):
        index = random.randint(0, chromosome.size()-1)

        # Using the chromosome_impl
        if ga.chromosome_impl is not None:
            chromosome.set_gene(ga.make_gene(ga.chromosome_impl()[index]), index)

        # Using the gene_impl
        elif ga.gene_impl is not None:
            chromosome.set_gene(ga.make_gene(ga.gene_impl()), index)

        # Exit because no gene creation method specified
        else:
            print("You did not specify any initialization constraints.")
            break

    return chromosome
```

Swap genes creates a copy of the chromosome and then loops through until enough gene swaps occur.
```python
def swap_genes(ga, old_chromosome):
    """Mutates a random gene in the chromosome and resets the fitness."""
    chromosome = ga.make_chromosome(old_chromosome.get_gene_list())

    # Loops until enough mutations occur
    for n in range(ceil(chromosome.size()*ga.gene_mutation_rate)):
        index_one = random.randint(0, chromosome.size()-1)
        index_two = random.randint(0, chromosome.size()-1)

        gene_one = chromosome.get_gene(index_one)
        gene_two = chromosome.get_gene(index_two)

        chromosome.set_gene(gene_one, index_two)
        chromosome.set_gene(gene_two, index_one)

    return chromosome
```
