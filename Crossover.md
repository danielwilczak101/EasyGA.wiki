## Use for Crossover

Crossover is broken down into population and individual methods. The population methods are used to select pairs of parents from the mating pool. The individual methods are used to cross pairs of parents.

```python
import EasyGA

# Create the Genetic algorithm.
ga = EasyGA.GA()

# Built-in decorators for implementing custom crossover:
#@EasyGA.Crossover_Methods._append_children_to_next_population
#@EasyGA.Crossover_Methods._genes_to_chromosome
#@EasyGA.Crossover_Methods._values_to_genes

# Built-in crossover population implementations:
ga.crossover_population_impl = EasyGA.Crossover_Methods.Population.sequential_selection  # Default
#ga.crossover_population_impl = EasyGA.Crossover_Methods.Population.random_selection

# Built-in crossover individual implementations:
ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.single_point  # Default
#ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.multi_point
#ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.uniform
#ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.Arithmetic.int_random
#ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.Arithmetic.int_weighted
#ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.Arithmetic.float_random
#ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.Arithmetic.float_weighted

# Run everything.
ga.evolve()
```

### Code for Crossover Methods

Crossover population methods work by selecting pairs parents from the mating pool and then crossing them. The new chromosome is made using the crossover individual methods and is saved in the next population. Crossover individual methods work by returning a new chromosome by crossing two parents.

#### Decorators

Decorators make it easier to write crossover methods. EasyGA comes with several built-in decorators.

##### Append Children to Next Population

Casts a collection of chromosomes to a list and appends them to the next population. Used for crossover population methods.

```python
@EasyGA.Crossover_Methods._append_children_to_next_population
```

Code:

```python
def append_children_to_next_population(crossover_method):
    """Appends the new chromosomes to the next population."""
    return lambda ga:\
        ga.population.append_children(
            list(crossover_method(ga, ga.population.mating_pool))
        )
```

##### Genes to Chromosome

Changes a method producing a collection of genes to a method producing a single chromosome. Used for crossover individual methods.

```python
@EasyGA.Crossover_Methods._genes_to_chromosome
```

Code:

```python
def genes_to_chromosome(crossover_method):
    """Converts a collection of genes into a chromosome.
    Note: Will recreate the gene list if given gene list.
          Methods used here do not construct gene lists
          and use yield for efficiency.
    """
    return lambda ga, parent_1, parent_2:\
        ga.make_chromosome(
            list(crossover_method(ga, parent_1, parent_2))
        )
```

##### Values to Genes

Changes a method producing a collection of values to a method producing a collection of genes (using generators to avoid taking up memory). Used for crossover individual methods.

```python
@EasyGA.Crossover_Methods._values_to_genes
```

Code:

```python
def values_to_genes(crossover_method):
    """Converts a collection of values into genes."""
    return lambda ga, parent_1, parent_2:\
        (ga.make_gene(value) for value in crossover_method(ga, parent_1, parent_2))
```

#### Population Methods

Crossover Population methods are used to select pairs of parents from the mating pool. Each pair of parents selected is then crossed to produce children using the Crossover Individual methods.

##### Sequential Selection

Sequential selection is one type of crossover population method. Sequential selection selects sequential pairs of parents from the mating pool so that each parent mates with its neighboring parents.

```python
ga.crossover_population_impl = EasyGA.Crossover_Methods.Population.sequential_selection
```

Code:

```python
@append_children_from_mating_pool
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

##### Random Selection

Random selection is another type of crossover population method. Random selection selects crosses each parent with another random parent in the mating pool.

```python
ga.crossover_population_impl = EasyGA.Crossover_Methods.Population.random_selection
```

Code:

```python
@append_children_from_mating_pool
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

#### Individual Methods

Crossover Individual methods are used to cross pairs of parents provided by the Crossover Population methods. Each pair of parents is combined to produce a child chromosome.

##### Single Point

Single point crossover is one type of crossover individual method. The genes of the parents are swapped at a random index.

```python
ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.single_point
```

Example:

```python
@genes_to_chromosome
def single_point(ga, parent_1, parent_2):
    """Cross two parents by swapping genes at one random point."""

    swap_index = random.randrange(len(parent_1))
    return deepcopy(parent_1[:swap_index] + parent_2[swap_index:])
```

=============================================================================
Update stuff below this point.
=============================================================================

#### Arithmetic Methods

The individual crossover methods also contain the arithmetic methods. Arithmetic methods are specific to numerical gene types and are not suitable for other data types, such as string genes. To cross two genes, a numerical value is chosen between them. This value may be selected randomly or as a weighted average.

Set `ga.crossover_individual_impl` with `Crossover_Methods.Individual.Arithmetic.float_random`.

```python
ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.Arithmetic.float_random
```

Example:

```python
import EasyGA
import random

# Create the Genetic algorithm
ga = EasyGA.GA()

# Crossover Individual method implementation
ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.Arithmetic.float_random

# Run Everything
ga.evolve()

# Print the current population
ga.population.print_all()
```

## Code for Crossover Methods
### Population Methods

Select sequential pairs from the mating pool. Every parent is paired with the previous parent. The first parent is paired with the last parent.

```python
def sequential_selection(ga):

    mating_pool = ga.population.get_mating_pool()

    for index in range(len(mating_pool)):  # for each parent in the mating pool
        ga.population.add_child(           #     add a child
            ga.crossover_individual_impl(  #         by crossing
                ga,                        #
                mating_pool[index],        #             the parent and
                mating_pool[index-1]       #             the previous parent
            )
        )
```

### Individual Methods

Cross two parents by swapping genes at one random point.

```python
def single_point(ga, parent_one, parent_two):

     index = random.randint(0, parent_one.size()-1)
     return ga.make_chromosome(parent_one.get_gene_list()[:index] + parent_two.get_gene_list()
```