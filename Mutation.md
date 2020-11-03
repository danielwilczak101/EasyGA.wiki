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

Single gene is another type of mutation individual method. It replaces a single gene in the chromosome with a new random value.

Set ```ga.mutation_individual_impl``` with ```Mutation_Methods.Individual.single_gene```

```python
ga.mutation_individual_impl = EasyGA.Mutation_Methods.Individual.single_gene
```

Example:
```python
import EasyGA
import random

# Create the Genetic algorithm
ga = EasyGA.GA()

# Mutation individual method implementation
ga.mutation_individual_impl = EasyGA.Mutation_Methods.Individual.single_gene

# Run Everything
ga.evolve()

# Print the current population
ga.population.print_all()
```

## Code for Mutation Methods
### Population Methods
Random Selection loops until enough mutations occur. Each time, looping through the population and randomly selecting chromosomes to mutate.
```python
def random_selection(ga):
    mutation_count = 0

    # Loop until enough mutations occur
    while mutation_count < ga.population.size()*ga.chromosome_mutation_rate:

        # Loop through the population
        for index in range(ga.population.size()):

            # Randomly apply mutations
            if random.uniform(0, 1) < ga.chromosome_mutation_rate:
                 mutation_count += 1
                 ga.population.set_chromosome(ga.mutation_individual_impl(ga, ga.population.get_chromosome(index)), index)
```

### Individual Methods
Whole Chromosome returns a new chromosome filled with new random values.
```python
def whole_chromosome(ga, chromosome):
    # Using the chromosome_impl to set every index inside of the chromosome
    if ga.chromosome_impl != None:
        return ga.make_chromosome([
                ga.make_gene(value)
            for value in ga.chromosome_impl()])

    # Using the gene_impl
    elif ga.gene_impl != None:
        return ga.make_chromosome([
                ga.make_gene(ga.gene_impl())
            for j in range(chromosome.size())])

    # Exit because no gene creation method specified
    else:
        print("You did not specify any initialization constraints.")
        return None
```
Single Gene loops until enough gene mutations occur. Each loop, it selects a random gene from the chromosome to mutate.
```python
def single_gene(ga, chromosome):
    chromosome.set_fitness(None)
    mutation_count = 0

    # Loops until enough mutations occur
    while mutation_count < chromosome.size()*ga.gene_mutation_rate:
        mutation_count += 1

        # Using the chromosome_impl
        if ga.chromosome_impl != None:
            index = random.randint(0, chromosome.size()-1)
            chromosome.set_gene(ga.make_gene(ga.chromosome_impl()[index]), index)

        # Using the gene_impl
        elif ga.gene_impl != None:
            index = random.randint(0, chromosome.size()-1)
            chromosome.set_gene(ga.make_gene(ga.gene_impl()), index)

        # Exit because no gene creation method specified
        else:
            print("You did not specify any initialization constraints.")
            break

    return chromosome
```