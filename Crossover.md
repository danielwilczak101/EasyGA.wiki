## Use for Crossover

Crossover is broken down into population and individual methods.

```python
ga.crossover_population_impl = EasyGA.Crossover_Methods.Population.sequential_selection
ga.crossover_population_impl = EasyGA.Crossover_Methods.Population.random_selection

ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.single_point
ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.uniform
ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.Arithmetic.int_random
ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.Arithmetic.int_weighted
ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.Arithmetic.float_random
ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.Arithmetic.float_weighted
```

EasyGA has a few built-in implementations of these methods under `Crossover_Methods`:

### Population Methods

Crossover Population methods are used to select pairs of parents from the mating pool. Each pair of parents selected is then crossed to produce children using the Crossover Individual methods.

Sequential selection is one type of Crossover Population method. Sequential selection selects sequential pairs of parents from the mating pool so that each parent mates with its neighbors.

Set `ga.crossover_population_impl` with `Crossover_Methods.Population.sequential_selection`.

```python
ga.crossover_population_impl = EasyGA.Crossover_Methods.Population.sequential_selection
```

Example:

```python
import EasyGA
import random

# Create the Genetic algorithm
ga = EasyGA.GA()

# Crossover Population method implementation
ga.crossover_population_impl = EasyGA.Crossover_Methods.Population.sequential_selection

# Run Everything
ga.evolve()

# Print the current population
ga.population.print_all()
```

### Individual Methods

Crossover Individual methods are used to cross pairs of parents provided by the Crossover Population methods. Each pair of parents is combined to produce a child chromosome.

Single point crossover is one type of Crossover Individual method. The genes of the parents are swapped at some index.

Set `ga.crossover_individual_impl` with `Crossover_Methods.Individual.single_point`.

```python
ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.single_point
```

Example:

```python
import EasyGA
import random

# Create the Genetic algorithm
ga = EasyGA.GA()

# Crossover Individual method implementation
ga.crossover_individual_impl = EasyGA.Crossover_Methods.Individual.single_point

# Run Everything
ga.evolve()

# Print the current population
ga.population.print_all()
```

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