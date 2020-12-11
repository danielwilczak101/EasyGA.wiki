<img height="300px" align="left" src="https://github.com/danielwilczak101/EasyGA/blob/media/images/surivior_selection.png" />

Survivor selection is the process responsible for filling the next generation with enough chromosomes after the children are added.

* [Use for Survivor Selection](https://github.com/danielwilczak101/EasyGA/wiki/Survivor-Selection#use-for-survivor-selection). 
* [Code for Survivor Selection](https://github.com/danielwilczak101/EasyGA/wiki/Survivor-Selection#code-for-parent-selection). 
* [Fill in Best](https://github.com/danielwilczak101/EasyGA/wiki/Survivor-Selection#fill-in-best). 
* [Fill in Random](https://github.com/danielwilczak101/EasyGA/wiki/Survivor-Selection#fill-in-random). 
* [Fill in Parents then Random](https://github.com/danielwilczak101/EasyGA/wiki/Survivor-Selection#fill-in-parents-then-random). 
* [Build your own](https://github.com/danielwilczak101/EasyGA/wiki/Survivor-Selection#build-your-own). 

<br />
<br />
<br />
<br />


## Use for Survivor Selection

Survivor selection chooses the chromosomes in the current population to be added onto the next population, along with all of the children that were already there.

```python
import EasyGA

# Create the Genetic algorithm.
ga = EasyGA.GA()

# Built-in decorator for implementing custom survivor selection:
#@EasyGA.Survivor_Selection._append_to_next_population

# Built-in survivor selection implementations:
ga.survivor_selection_impl = EasyGA.Survivor_Selection.fill_in_best  # Default
#ga.survivor_selection_impl = EasyGA.Survivor_Selection.fill_in_random
#ga.survivor_selection_impl = EasyGA.Survivor_Selection.fill_in_parents_then_random

# Run everything.
ga.evolve()
```

## Code for Parent Selection

Survivor selection works by selecting chromosomes from the population and adding them to the mating next population. This may be done by two methods:

- Use `ga.population.append_children(chromosome_list)` to append a list of chromosomes to the next population.
- Use `ga.population.add_child(chromosome)` to add a single chromosome to the next population.

### Decorators

Decorators make it easier to write survivor selection methods. EasyGA comes with one built-in decorators.

#### Append to Next Population

Automatically appends a collection of chromosomes to the next population, so you only have to return a list of chromosomes or yield chromosomes individually.

```python
@EasyGA.Survivor_Selection._append_to_next_population
```

Code:

```python
def _append_to_next_population(survivor_method):
    """Appends the selected chromosomes to the next population."""
    return lambda ga: ga.population.append_children(survivor_method(ga))
```

### Fill in Best

Fill in best is one type of survivor selection method. It simply selects the best chromosomes from the population. This is a part of elitism and guarantees the best chromosomes always move to the next population.

```python
ga.survivor_selection_impl = EasyGA.Survivor_Selection.fill_in_best
```

Code:

```python
@_append_to_next_population
def fill_in_best(ga):
    """Fills in the next population with the best chromosomes from the last population"""

    needed_amount = len(ga.population) - len(ga.population.next_population)
    return ga.population[:needed_amount]
```

### Fill in Random

Fill in random is another type of survivor selection method. It selects the chromosomes randomly from the population. The same chromosome cannot be selected twice here.

```python
ga.survivor_selection_impl = EasyGA.Survivor_Selection.fill_in_random
```

Code:

```python
@_append_to_next_population
def fill_in_random(ga):
    """Fills in the next population with random chromosomes from the last population"""

    needed_amount = len(ga.population) - len(ga.population.next_population)
   return random.sample(ga.population, needed_amount)
```

### Fill in Parents then Random

Fill in parents then random is another type of survivor selection method. It selects parent chromosomes from the mating pool first followed by random chromosomes in the population. This is essentially a mixture of filling in the best and random chromosomes, using the status of being a parent as an indicator that a chromosome is good. The same chromosome cannot be selected twice here.

```python
ga.survivor_selection_impl = EasyGA.Survivor_Selection.fill_in_parents_then_random
```

Code:

```python
@_append_to_next_population
def fill_in_parents_then_random(ga):
    """Fills in the next population with all parents followed by random chromosomes from the last population"""

    needed_amount = len(ga.population) - len(ga.population.next_population)
    parent_amount = min(len(ga.population.mating_pool), needed_amount)
    random_amount = needed_amount - parent_amount

    # Only parents are used.
    if random_amount == 0:
        return ga.population.mating_pool[:parent_amount]

    # Parents need to be removed from the random sample to avoid dupes.
    else:
        return ga.population.mating_pool +\
               random.sample(set(ga.population)-set(ga.population.mating_pool), random_amount)
```

## Build your own

There are many forms of survivor selection in the literature which may suit your specific problem better than any of the built-in methods. For example, you may want to avoid selecting chromosomes which are very similar to improve genetic diversity.

To build your own survivor selection method, EasyGA comes with a built-in decorator which handles the process of adding the chromosomes to the next population, provided a collection of chromosomes is given. If you wish to manually add chromosomes to the next population, you may use either of the following two methods:

- Use `ga.population.append_children(chromosome_list)` to append a list of chromosomes to the next population.
- Use `ga.population.add_child(chromosome)` to add a single chromosome to the next population.

Example:

Using the example above, we allow the best chromosome to survive along with the best chromosomes which do not have the all of the same genes as the best chromosome.

```python
import EasyGA

# Create the Genetic algorithm.
ga = EasyGA.GA()


# Custom implementation of the survivor selection method.
@EasyGA.Survivor_Selection._append_to_next_population
def survivor_selection_impl(ga):
    needed_amount = len(ga.population) - len(ga.population.next_population)
    if needed_amount > 0:
        best_chromosome = ga.population[0]
        yield best_chromosome
        needed_amount -= 1

        # Loop through the population
        for chromosome in ga.population:

            # Stop if enough chromosomes survive
            if needed_amount <= 0:
                break

            # Add chromosome if not all of the genes are the same
            if not all(best_gene.value == gene.value for best_gene, gene in zip(best_chromosome, chromosome))
                yield chromosome
                needed_amount -= 1


# Setting the survivor selection method.
ga.survivor_selection_impl = survivor_selection_impl

# Run everything.
ga.evolve()
```
