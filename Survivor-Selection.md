## Use for Survivor Selection
### Fill in Best
This is the method that fills in the next population with the best chromosomes from the last population.
```python
ga.Survivor_Selection_impl = EasyGA.Survivor_Selection.fill_in_best
```
Example:
```python
import EasyGA
import random

# Create the Genetic Algorithm
ga = EasyGA.GA()

# Implement the Survivor Selection Method
ga.Survivor_Selection_impl = EasyGA.Survivor_Selection.fill_in_best

# Run the algorithm
ga.evolve()

# Print the survivors
ga.population.print_all()
```
### Fill in Random
This is the method that fills in the next population with random chromosomes from the last population
```python
ga.Survivor_Selection_impl = EasyGA.Survivor_Selection.fill_in_random
```
Example:
```python
import EasyGA
import random

# Create the Genetic Algorithm
ga = EasyGA.GA()

# Implement the Survivor Selection Method
ga.Survivor_Selection_impl = EasyGA.Survivor_Selection.fill_in_random

# Run the algorithm
ga.evolve()

# Print the survivors
ga.population.print_all()
```
### Fill in Parents then Random
This is the method that fills in the next population with all parents followed by random chromosomes from the last population
```python
ga.Survivor_Selection_impl = EasyGA.Survivor_Selection.fill_in_parents_then_random
```
Example:
```python
import EasyGA
import random

# Create the Genetic Algorithm
ga = EasyGA.GA()

# Implement the Survivor Selection Method
ga.Survivor_Selection_impl = EasyGA.Survivor_Selection.fill_in_parents_then_random

# Run the algorithm
ga.evolve()

# Print the survivors
ga.population.print_all()
```
## Code for Survivor Selection
### Fill in Best
Will bring the best-performing chromosomes from the current generation.

```python
ga.Survivor_Selection_impl = Survivor_Selection.fill_in_best
```
Code:
```python
def fill_in_best(ga):
    """Fills in the next population with the best chromosomes from the last population"""

    needed_amount = ga.population.size()-len(ga.population.next_population)
    ga.population.append_children(
        ga.population.get_chromosome_list()[:needed_amount]
    )
```
### Fill in Random
Will bring in random survivors from the last population into the new generation.
```python 
ga.Survivor_Selection_impl = EasyGA.Survivor_Selection.fill_in_random
```
Code:
```python
def fill_in_random(ga):
    """Fills in the next population with random chromosomes from the last population"""

    needed_amount = ga.population.size()-ga.population.total_children()

    ga.population.append_children([              # add in chromosomes
        random.choice(                           #     randomly
            ga.population.get_chromosome_list()  #         from the population
        )                                        # 
    for n in range(needed_amount)])              # until the next population is full
```
### Fill in Parents then Random
Fills in the population of the next generation a number of the population's parents, and then fills in the rest of the space with random chromosomes from the previous genration.
#### Code currently being updated
```python
ga.Survivor_Selection_impl = EasyGA.Survivor_Selection.fill_in_parents_then_random
```
Code:
```python
def fill_in_parents_then_random(ga):
    """Fills in the next population with all parents followed by random chromosomes from the last population"""

    needed_amount = ga.population.size()-ga.population.total_children()
    parent_amount = max(len(ga.population.get_mating_pool()), needed_amount)
    random_amount = needed_amount - parent_amount

    ga.population.append_children(                       # add in chromosomes
        ga.population.get_mating_pool()[:parent_amount]  #     from the mating pool
    )                                                    # 

    ga.population.append_children([              # add in chromosomes
        random.choice(                           #     randomly
            ga.population.get_chromosome_list()  #         from the population
        )                                        # 
    for n in range(random_amount)])              # until the next population is full
```
## Build your own