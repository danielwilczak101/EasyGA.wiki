<img height="300px" align="left" src="https://github.com/danielwilczak101/EasyGA/blob/media/images/crossover.png" />

Crossover is the process responsible for creating new chromosomes based on the mating pool and adding them to the population.

* [Use for Crossover](https://github.com/danielwilczak101/EasyGA/wiki/Crossover#use-for-crossover). 
* [Code for Crossover](https://github.com/danielwilczak101/EasyGA/wiki/Crossover#code-for-crossover-methods).
* [ - Decorators ](https://github.com/danielwilczak101/EasyGA/wiki/Crossover#decorators).
* [ - Population Methods](https://github.com/danielwilczak101/EasyGA/wiki/Crossover#population-methods). 
* [ - Individual Methods](https://github.com/danielwilczak101/EasyGA/wiki/Crossover#individual-methods). 
* [ --- Arithmetic Methods](https://github.com/danielwilczak101/EasyGA/wiki/Crossover#arithmetic-methods). 
* [ --- Permutation Methods](https://github.com/danielwilczak101/EasyGA/wiki/Crossover#arithmetic-methods). 
* [Build your own](https://github.com/danielwilczak101/EasyGA/wiki/Crossover#build-your-own). 

View the [source code here](https://github.com/danielwilczak101/EasyGA/blob/master/src/crossover/crossover_methods.py).

<br />
<br />

## Use for Crossover

Crossover is broken down into population and individual methods. The population methods are used to select pairs of parents from the mating pool. The individual methods are used to cross pairs of parents.

```python
import EasyGA

# Create the Genetic algorithm.
ga = EasyGA.GA()

# Built-in decorators for implementing custom crossover:
#@EasyGA.Crossover_Methods._append_children_to_next_population
#@EasyGA.Crossover_Methods._check_weight
#@EasyGA.Crossover_Methods._genes_to_chromosome
#@EasyGA.Crossover_Methods._values_to_genes

# Built-in crossover population implementations:
ga.crossover_population_impl = EasyGA.Crossover_Methods.Population.sequential_selection  # Default
#ga.crossover_population_impl = EasyGA.Crossover_Methods.Population.random_selection

# Built-in crossover individual implementations:
ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.single_point  # Default
#ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.multi_point
#ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.uniform
#ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.Arithmetic.average
#ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.Arithmetic.extrapolate
#ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.Arithmetic.random
#ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.Permutation.ox1

# Run everything.
ga.evolve()
```

## Code for Crossover Methods
View the [source code here](https://github.com/danielwilczak101/EasyGA/blob/master/src/crossover/crossover_methods.py).

Crossover population methods work by selecting pairs parents from the mating pool and then crossing them. The new chromosome is made using the crossover individual methods and is saved in the next population. Crossover individual methods work by returning a new chromosome by crossing two parents.

A local helper function `randround` is used to round up or down randomly, depending on which is closer. These are used to keep integer genes in some methods.

```python
# Round to an integer near x with higher probability
# the closer it is to that integer.
randround = lambda x: int(x + random.random())
```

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

#### Check Weight

Checks if the weight is between 0 and 1 before running. Otherwise throws a value error. May occur when using ga.adapt with a crossover method that does not allow weights outside this range, which will catch the error and redo with valid weight.

```python
@EasyGA.Crossover_Methods._check_weight
```

Code:

```python
def _check_weight(individual_method):
    """Checks if the weight is between 0 and 1 before running.
    Exception may occur when using ga.adapt, which will catch
    the error and try again with valid weight.
    """

    def new_method(ga, parent_1, parent_2, weight):

        if 0 < weight < 1:
            return individual_method(ga, parent_1, parent_2, weight)
        else:
            raise ValueError("Weight must be between 0 and 1 when using the given crossover method.")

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
def sequential_selection(ga, mating_pool):
    """Select sequential pairs from the mating pool.
    Every parent is paired with the previous parent.
    The first parent is paired with the last parent.
    """

    for index in range(len(mating_pool)):    # for each parent in the mating pool
        yield ga.crossover_individual_impl(  #     apply crossover to
            ga,                              # 
            mating_pool[index],              #         the parent and
            mating_pool[index-1]             #         the previous parent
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
def random_selection(ga, mating_pool):
    """Select random pairs from the mating pool.
    Every parent is paired with a random parent.
    """

    for parent in mating_pool:                # for each parent in the mating pool
        yield ga.crossover_individual_impl(   #     apply crossover to
            ga,                               # 
            parent,                           #         the parent and
            random.choice(mating_pool)        #         a random parent
        )
```

### Individual Methods

Crossover Individual methods are used to cross pairs of parents provided by the Crossover Population methods. Each pair of parents is combined to produce a child chromosome. A weight parameter is used to determine which parent the child will become closer to. If the weight is closer to 0, the first parent is used less. If the weight is closer to 1, the second parent is used less.

The exact formula for the weighted distribution is given by rand_num = (1-(1-x)^<sup>t</sup>)<sup>1/t</sup>, where x is a random value between 0 and 1 and t = 2*weight if weight < 0.5 or t = 0.5/(1-weight) if weight > 0.5. This produces random values between 0 and 1 with a skew towards the side the weight is on. This is then rescaled using lo + (hi-lo) * rand_num to get random values between lo and hi.

#### Single Point

Single point crossover is one type of crossover individual method. The genes of the parents are swapped at a random index.

```python
ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.single_point
```

Code:

```python
@_check_weight
@_genes_to_chromosome
def single_point(ga, parent_1, parent_2, weight = 0.5):
    """Cross two parents by swapping genes at one random point."""

    # Equally weighted indexes
    if weight == 0.5:
        swap_index = random.randrange(N)

    # Use weighted random index.
    else:
        n = min(len(parent_1), len(parent_2))
        t = 2*weight if (weight < 0.5) else 0.5 / (1-weight)
        x = random.random()
        swap_index = int(n * (1-(1-x)**t)**(1/t))

    # Randomly choose which parent's genes are selected first.
    if random.choice([True, False]):
        return parent_1[:swap_index] + parent_2[swap_index:]
    else:
        return parent_2[:-swap_index] + parent_1[-swap_index:]
```

#### Uniform

Uniform is another type of crossover individual method. The genes at each index are chosen randomly from both parents.

```python
ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.uniform
```

Code:

```python
@_check_weight
@_genes_to_chromosome
def uniform(ga, parent_1, parent_2, weight = 0.5):
    """Cross two parents by swapping all genes randomly."""

    for gene_pair in zip(parent_1, parent_2):
        yield random.choice(gene_pair, cum_weights = [weight, 1])
```

### Arithmetic Methods

The individual crossover methods also contain the arithmetic methods. Arithmetic methods are specific to numerical gene types and are not suitable for other data types, such as string genes. To cross two genes, a numerical value is chosen between them. This value may be selected randomly or as a weighted average.

#### Average

Average is another type of crossover individual arithmetic method. The average value of each gene is chosen from the parents. This method is useful for most problems with numerical genes.

If a negative weight is given, this method turns into the extrapolate method.

```python
ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.Arithmetic.average
```

Code:

```python
@_genes_to_chromosome
@_values_to_genes
def average(ga, parent_1, parent_2, weight = 0.5):
    """Cross two parents by taking the average of the genes."""

    values_1 = parent_1.gene_value_iter
    values_2 = parent_2.gene_value_iter

    for value_1, value_2 in zip(values_1, values_2):

        value = weight*value_1 + (1-weight)*value_2

        if type(value_1) == type(value_2) == int:
            value = round(value + random.uniform(-0.5, 0.5))

        yield value
```

#### Extrapolate

Extrapolate is one type of crossover individual arithmetic method. Extrapolating is equivalent to averaging but with negative weights, which produces chromosomes which lie on the opposite side of the 1st parent compared to the 2nd parent. This method is useful for problems where the solution is best approached from only one direction, which makes averaging an infeasible crossover technique.

If a negative weight is given, this method turns into the average method.

```python
ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.Arithmetic.extrapolate
```

Code:

```python
@_genes_to_chromosome
@_values_to_genes
def extrapolate(ga, parent_1, parent_2, weight = 0.5):

    """Cross two parents by extrapolating towards the first parent.
    May result in gene values outside the expected domain.
    """

    values_1 = parent_1.gene_value_iter
    values_2 = parent_2.gene_value_iter

    for value_1, value_2 in zip(values_1, values_2):

        value = (2-weight)*value_1 + (weight-1)*value_2

        if type(value_1) == type(value_2) == int:
            value = round(value + random.uniform(-0.5, 0.5))

        yield value
```

#### Random

Random is one type of crossover individual arithmetic method meant for integer or float data types. A random gene is chosen between the genes from the parents.

```python
ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.Arithmetic.random
```

Code:

```python
@_check_weight
@_genes_to_chromosome
@_values_to_genes
def random(ga, parent_1, parent_2, weight = 0.5):
    """Cross two parents by taking a random integer or float value between each of the genes."""

    values_1 = parent_1.gene_value_iter
    values_2 = parent_2.gene_value_iter

    for value_1, value_2 in zip(values_1, values_2):

        # Use equally weighted values.
        if weight == 0.5:
            value = random.uniform(value_1, value_2)

        # Use weighted random value, which gives values closer
        # to value_1 if weight < 0.5 or values closer to value_2
        # if weight > 0.5.
        else:
            t = 2*weight if (weight < 0.5) else 0.5 / (1-weight)
            x = random.random()
            value = value_1 + (value_2-value_1) * (1-(1-x)**t)**(1/t)

        if type(value_1) == type(value_2) == int:
            value = round(value + random.uniform(-0.5, 0.5))

        yield value
```

### Permutation Methods
The individual crossover methods also contain the permutation methods. Permutation methods are specific to chromosomes based on permutating values e.g. a random shuffling of values.

#### OX1
OX1 is one type of crossover individual permutation method. A random segment of genes is taken from one parent and the remaining genes from the second parent are filled in sequentially.

```python
ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.Permutation.ox1
```

Code:

```python
@_check_weight
@_genes_to_chromosome
def ox1(ga, parent_1, parent_2, weight = 0.5):
    """Cross two parents by slicing out a random part of one parent
    and then filling in the rest of the genes from the second parent."""

    # Swap with weighted probability so that most of the genes
    # are taken directly from parent 1.
    if random.choices([0, 1], cum_weights = [weight, 1]) == 1:
        parent_1, parent_2 = parent_2, parent_1

    # Extract genes from parent 1 between two random indexes
    index_2 = random.randrange(1, len(parent_1))
    index_1 = random.randrange(index_2)

    # Create copies of the gene lists
    gene_list_1 = [None]*index_1 + parent_1[index_1:index_2] + [None]*(len(parent_1)-index_2)
    gene_list_2 = list(parent_2)

    input_index = 0

    # For each gene from the second parent
    for _ in range(len(gene_list_2)):

        # Remove it if it is already used
        if gene_list_2[-1] in gene_list_1:
            gene_list_2.pop(-1)

        # Add it if it has not been used
        else:
            if input_index == index_1:
                input_index = index_2
            gene_list_1[input_index] = gene_list_2.pop(-1)
            input_index += 1

    return gene_list_1
```

## Build your own

There are many crossover methods in the literature which may suit your specific problem better than any of the built-in methods. For example, your problem may involve 10 random integer genes from 0 to 100 such that the sum of all of the genes are equal to 100. This could represent a spending budget, with the genes representing where things are spent. For this problem you may want to take average integer genes rounded down and then adding 1 to random genes less than 100 until the total sum is 100.

The built-in methods allow for easy defining of custom crossover methods without dealing with a lot of the GA structure. To define your own individual method for crossing two parents, you may return a collection of values, genes, or make the chromosome yourself.

Note that you must accept the ga, the two parents, and the weight as inputs.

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
def crossover_individual_impl(ga, parent_1, parent_2, weight):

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
            value_list[index] += 1
            value_sum += 1

    return value_list


# Setting the crossover method.
ga.crossover_individual_impl = crossover_individual_impl

# Run everything.
ga.evolve()
```
