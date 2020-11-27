## Use for Crossover

Crossover is broken down into population and individual methods. The population methods are used to select pairs of parents from the mating pool. The individual methods are used to cross pairs of parents.

```python
import EasyGA

# Create the Genetic algorithm.
ga = EasyGA.GA()

# Built-in decorators for implementing custom crossover:
#@EasyGA.Crossover_Methods._append_children_to_next_population
#@EasyGA.Crossover_Methods._genes_to_chromosome
#@EasyGA.Crossover_Methods._deepcopy_genes
#@EasyGA.Crossover_Methods._values_to_genes

# Built-in crossover population implementations:
ga.crossover_population_impl = EasyGA.Crossover_Methods.Population.sequential_selection  # Default
#ga.crossover_population_impl = EasyGA.Crossover_Methods.Population.random_selection

# Built-in crossover individual implementations:
ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.single_point  # Default
#ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.multi_point
#ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.uniform
#ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.Arithmetic.random
#ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.Arithmetic.average

# Run everything.
ga.evolve()
```

## Code for Crossover Methods

Crossover population methods work by selecting pairs parents from the mating pool and then crossing them. The new chromosome is made using the crossover individual methods and is saved in the next population. Crossover individual methods work by returning a new chromosome by crossing two parents.

### Decorators

Decorators make it easier to write crossover methods. EasyGA comes with several built-in decorators.

#### Append Children to Next Population

Casts a collection of chromosomes to a list and appends them to the next population. Used for crossover population methods.

```python
@EasyGA.Crossover_Methods._append_children_to_next_population
```

Code:

```python
def _append_children_to_next_population(population_method):
    """Appends the new chromosomes to the next population.
    Also modifies the input to include the mating pool.
    """

    return lambda ga:\
        ga.population.append_children(
            list(population_method(ga, ga.population.mating_pool))
        )
```

#### Weak Check Exceptions

Checks if crossing the first two chromosomes in the mating pool causes an exception.

```python
@EasyGA.Crossover_Methods._weak_check_exceptions
```

Code:

```python
def _weak_check_exceptions(population_method):
    """Checks if the first two chromosomes can be crossed."""

    def new_method(ga, mating_pool):

        for gene in ga.crossover_individual_impl(ga, mating_pool[0], mating_pool[1]):
            if isinstance(gene.value, Exception):
                raise gene.value
        else:
            return population_method(ga, ga.population.mating_pool)

    return new_method
```

#### Strong Check Exceptions

Checks if any of the crossed genes has an exception. Very slow and not recommended. Consider instead checking if the chosen crossover individual method accepts the types of genes you wish to use.

```python
@EasyGA.Crossover_Methods._strong_check_exceptions
```

Code:

```python
def _strong_check_exceptions(population_method):
    """Checks if every pair of selected chromosomes can be crossed.
    Warning: Very slow, consider comparing the types of genes
             allowed to the method used beforehand instead.
    """

    def new_method(ga, mating_pool):

        next_population = list(population_method(ga, ga.population.mating_pool))

        for chromosome in next_population:
            for gene in chromosome:
                if isinstance(gene.value, Exception):
                    raise gene.value
        else:
            return next_population

    return new_method
```

#### Genes to Chromosome

Changes a method producing a collection of genes to a method producing a single chromosome. Used for crossover individual methods.

```python
@EasyGA.Crossover_Methods._genes_to_chromosome
```

Code:

```python
def _genes_to_chromosome(individual_method):
    """Converts a collection of genes into a chromosome.
    Note: Will recreate the gene list if given gene list.
          Built-in methods do not construct gene lists
          and use yield for efficiency.
    """

    return lambda ga, parent_1, parent_2:\
        ga.make_chromosome(
            list(individual_method(ga, parent_1, parent_2))
        )
```

#### Deepcopy Genes

Changes a method producing a collection of genes to a method producing copies of the genes (using generators to avoid taking up memory). Used for crossover individual methods to avoid having chromosomes sharing genes.

```python
@EasyGA.Crossover_Methods._deepcopy_genes
```

Code:

```python
def _deepcopy_genes(individual_method):
    """Deepcopies the genes to avoid sharing genes with parents.
    Returns a generator of genes to avoid storing a new list.
    """

    return lambda ga, parent_1, parent_2:\
        (
            deepcopy(gene)
            for gene
            in individual_method(ga, parent_1, parent_2)
        )
```

#### Values to Genes

Changes a method producing a collection of values to a method producing a collection of genes (using generators to avoid taking up memory). Used for crossover individual methods.

```python
@EasyGA.Crossover_Methods._values_to_genes
```

Code:

```python
def _values_to_genes(individual_method):
    """Converts a collection of values into genes.
    Returns a generator of genes to avoid storing a new list.
    """

    return lambda ga, parent_1, parent_2:\
        (
            ga.make_gene(value)
            for value
            in individual_method(ga, parent_1, parent_2)
        )
```

### Population Methods

Crossover Population methods are used to select pairs of parents from the mating pool. Each pair of parents selected is then crossed to produce children using the Crossover Individual methods.

#### Sequential Selection

Sequential selection is one type of crossover population method. Sequential selection selects sequential pairs of parents from the mating pool so that each parent mates with its neighboring parents.

```python
ga.crossover_population_impl = EasyGA.Crossover_Methods.Population.sequential_selection
```

Code:

```python
@_append_children_from_mating_pool
@_weak_check_exceptions
def sequential_selection(ga, mating_pool):
    """Select sequential pairs from the mating pool.
    Every parent is paired with the previous parent.
    The first parent is paired with the last parent.
    """

    for index in range(len(mating_pool)):    # for each parent in the mating pool
        yield ga.crossover_individual_impl(  #     apply crossover to
                  ga,                        # 
                  mating_pool[index],        #         the parent and
                  mating_pool[index-1]       #         the previous parent
              )
```

#### Random Selection

Random selection is another type of crossover population method. Random selection selects crosses each parent with another random parent in the mating pool.

```python
ga.crossover_population_impl = EasyGA.Crossover_Methods.Population.random_selection
```

Code:

```python
@_append_children_from_mating_pool
@_weak_check_exceptions
def random_selection(ga, mating_pool):
    """Select random pairs from the mating pool.
    Every parent is paired with a random parent.
    """

    for parent in mating_pool:                # for each parent in the mating pool
        yield ga.crossover_individual_impl(   #     apply crossover to
                  ga,                         # 
                  parent,                     #         the parent and
                  random.choice(mating_pool)  #         a random parent
              )
```

### Individual Methods

Crossover Individual methods are used to cross pairs of parents provided by the Crossover Population methods. Each pair of parents is combined to produce a child chromosome.

#### Single Point

Single point crossover is one type of crossover individual method. The genes of the parents are swapped at a random index.

```python
ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.single_point
```

Code:

```python
@_genes_to_chromosome
@_deepcopy_genes
def single_point(ga, parent_1, parent_2):
    """Cross two parents by swapping genes at one random point."""

    swap_index = random.randrange(len(parent_1))
    return parent_1[:swap_index] + parent_2[swap_index:]
```

#### Uniform

Uniform is another type of crossover individual method. The genes at each index are chosen randomly from both parents.

```python
ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.uniform
```

Code:

```python
@_genes_to_chromosome
@_deepcopy_genes
def uniform(ga, parent_1, parent_2):
    """Cross two parents by swapping all genes randomly."""

    for gene_pair in zip(parent_1, parent_2):
        yield random.choice(gene_pair)
```

### Arithmetic Methods

The individual crossover methods also contain the arithmetic methods. Arithmetic methods are specific to numerical gene types and are not suitable for other data types, such as string genes. To cross two genes, a numerical value is chosen between them. This value may be selected randomly or as a weighted average.

#### Random

Random is one type of crossover individual arithmetic method meant for integer or float data types. A random gene is chosen between the genes from the parents.

```python
ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.Arithmetic.random
```

Code:

```python
@_genes_to_chromosome
@_values_to_genes
def random(ga, parent_1, parent_2):
    """Cross two parents by taking a random integer or float value between each of the genes."""

    value_iter_1 = parent_1.gene_value_iter
    value_iter_2 = parent_2.gene_value_iter

    for value_1, value_2 in zip(value_iter_1, value_iter_2):
        if type(value_1) == type(value_2) == int:
            yield random.randint(*sorted([value_1, value_2]))
        else:
            try:
                yield random.uniform([value_1, value_2])
            except:
                yield ValueError("Unhandled gene type found. Use integer or float genes.")
```

#### Average

Average is another type of crossover individual arithmetic method. The average value of each gene is chosen from the parents.

```python
ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.Arithmetic.average
```

Code:

```python
@_genes_to_chromosome
@_values_to_genes
def average(ga, parent_1, parent_2):
    """Cross two parents by taking the average value between each of the genes."""

    value_iter_1 = parent_1.gene_value_iter
    value_iter_2 = parent_2.gene_value_iter

    for value_1, value_2 in zip(value_iter_1, value_iter_2):
        if type(value_1) == type(value_2) == int:
            yield (value_1+value_2)//2
        else:
            try:
                yield (value_1+value_2)/2
            except:
                raise ValueError("Could not take the average of the gene values. Use integer or float genes.")
```

## Build your own

There are many crossover methods in the literature which may suit your specific problem better than any of the built-in methods. For example, your problem may involve 10 random integer genes from 0 to 100 such that the sum of all of the genes are equal to 100. This could represent a spending budget, with the genes representing where things are spent. For this problem you may want to take average integer genes rounded down and then adding 1 to random genes less than 100 until the total sum is 100.

The built-in methods allow for easy defining of custom crossover methods without dealing with a lot of the GA structure. To define your own individual method for crossing two parents, you may return a collection of values, genes, or make the chromosome yourself.

Example:

Using the example above, we show the following code:

```python
import random
import EasyGA

# Create the Genetic algorithm.
ga = EasyGA.GA()


# Custom implementation of the crossover individual method.
@EasyGA.crossover_Methods._genes_to_chromosome
@EasyGA.crossover_Methods._values_to_chromosome
def crossover_individual_impl(ga, chromosome):

    # get gene values
    value_iter_1 = parent_1.gene_value_iter
    value_iter_2 = parent_2.gene_value_iter

    # list of average gene values
    value_list = [
        (value_1+value_2) // 2
        for value_1, value_2
        in zip(value_iter_1, value_iter_2)
    ]

    value_sum = sum(value_list)

    # ensure the sum adds up to 100
    while value_sum < 100:

        # add onto a random gene
        index = random.randrange(len(value_list))
        if value_list[index] < 100:
            value_list += 1
            value_sum  += 1

    return value_list


# Setting the crossover method.
ga.crossover_individual_impl = crossover_individual_impl

# Run everything.
ga.evolve()
```
