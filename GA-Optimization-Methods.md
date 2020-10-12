PUT THE SMALL NAVIGATION HERE TO MAKE IT EASIER TO JUMP TO THAT SECTION

# Initialization
This is the method that the initial population is made from.

```python
self.initialization_impl = Initialization_Methods.random_initialization
```

Example:
```python
import EasyGA
import random


# Create the Genetic algorithm
ga = EasyGA.GA()

# Initialization function.
self.initialization_impl = Initialization_Methods.random_initialization

# Run Everything
ga.evolve()
```


# Parent Selection
Parent selection chooses the best chromosomes to move on to the next generation.

```python
ga.parent_selection_impl = ga.Parent_Selection.Tournament.with_replacement
ga.parent_selection_impl = ga.Parent_Selection.Roulette.roulette_selection
```

EasyGA has a few built-in implementations of this method under Parent_Selection:
### Tournament Selection
Tournament Selection runs multiple tournaments between chromosomes, where the winners have the best fitness. These chromosomes are selected for the next generation.


Set 'ga.parent_selection_impl' with 'Parent_Selection.Tournament.with_replacement' **(with_replacement is a variation of tournament)**
```python
ga.parent_selection_impl = ga.Parent_Selection.Tournament.with_replacement
```
Example:
```python
import EasyGA
import random


# Create the Genetic algorithm
ga = EasyGA.GA()

# Tournament implementation
ga.parent_selection_impl = ga.Parent_Selection.Tournament.with_replacement

# Run Everything
ga.evolve()

# Print the current population
ga.population.print_all()
```
### Roulette Selection
Roulette Selection assigns each chromosome a relative probability based on their fitnesses. Then randomly selects one based on their probability.

You can set it as the '.parent_selection_impl' with 'Parent_Selection.Roulette.roulette_selection'
```python
ga.parent_selection_impl = ga.Parent_Selection.Roulette.roulette_selection
```

Example:
```python
import EasyGA
import random


# Create the Genetic algorithm
ga = EasyGA.GA()

# Tournament implementation
ga.parent_selection_impl = ga.Parent_Selection.Roulette.roulette_selection

# Run Everything
ga.evolve()

# Print the current population
ga.population.print_all()
```
# Survivor Selection

# Crossover

# Mutation

# Termination Point
These function are used to end the genetic algorithm at a given point.

### Fitness Based
Takes the initialization inputs and choreographs them to output the type of population with the given parameters.
```python
self.termination_impl = Termination_Methods.generation_based
```
Code:
```python
import EasyGA
import random

# Create the Genetic algorithm
ga = EasyGA.GA()

# End at generation 100
ga.generation_goal =  100

ga.evolve()

ga.population.print_all()
```
