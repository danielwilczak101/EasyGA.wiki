* [Initialization](https://github.com/danielwilczak101/EasyGA/wiki/Using-Built-In-GA-Optimization-Methods#initialization) - How the initial population is created.  
* [Parent Selection](https://github.com/danielwilczak101/EasyGA/wiki/Using-Built-In-GA-Optimization-Methods#parent-selection) - How the parents are selected for crossover.  
  * [Tournament Selection](https://github.com/danielwilczak101/EasyGA/wiki/Using-Built-In-GA-Optimization-Methods#tournament-selection) 
  * [Roulette Selection](https://github.com/danielwilczak101/EasyGA/wiki/Using-Built-In-GA-Optimization-Methods#roulette-selection) 
* [Crossover](https://github.com/danielwilczak101/EasyGA/wiki/Using-Built-In-GA-Optimization-Methods#crossover) - How the parents genes should be crossed to create offspring.    
* [Mutation](https://github.com/danielwilczak101/EasyGA/wiki/Using-Built-In-GA-Optimization-Methods#mutation) - How chromosomes are mutated during the generation.  
* [Survivor Selection](https://github.com/danielwilczak101/EasyGA/wiki/Using-Built-In-GA-Optimization-Methods#survivor-selection) - Selecting which chromosomes should be passed to the next population regardless of parent selection.      
* [Termination Point](https://github.com/danielwilczak101/EasyGA/wiki/Using-Built-In-GA-Optimization-Methods#termination-point) - When should the process of evolution end.
  * [Generation Based](https://github.com/danielwilczak101/EasyGA/wiki/Using-Built-In-GA-Optimization-Methods#generation-based)    
* [Build Your Own](https://github.com/danielwilczak101/EasyGA/wiki/Using-Built-In-GA-Optimization-Methods#build-your-own) - How to create your own function that can be embed into EasyGA 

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
self.initialization_impl = EasyGA.Initialization_Methods.random_initialization

# Run Everything
ga.evolve()
```


# Parent Selection
Parent selection chooses the best chromosomes to move on to the next generation.

```python
ga.parent_selection_impl = EasyGA.Parent_Selection.Tournament.with_replacement
ga.parent_selection_impl = EasyGA.Parent_Selection.Roulette.roulette_selection
```

EasyGA has a few built-in implementations of this method under Parent_Selection:
### Tournament Selection
Tournament Selection runs multiple tournaments between chromosomes, where the winners have the best fitness. These chromosomes are selected for the next generation.


Set 'ga.parent_selection_impl' with 'Parent_Selection.Tournament.with_replacement' **(with_replacement is a variation of tournament)**
```python
ga.parent_selection_impl = EasyGA.Parent_Selection.Tournament.with_replacement
```
Example:
```python
import EasyGA
import random


# Create the Genetic algorithm
ga = EasyGA.GA()

# Tournament implementation
ga.parent_selection_impl = EasyGA.Parent_Selection.Tournament.with_replacement

# Run Everything
ga.evolve()

# Print the current population
ga.population.print_all()
```
### Roulette Selection
Roulette Selection assigns each chromosome a relative probability based on their fitnesses. Then randomly selects one based on their probability.

You can set it as the '.parent_selection_impl' with 'Parent_Selection.Roulette.roulette_selection'
```python
ga.parent_selection_impl = EasyGA.Parent_Selection.Roulette.roulette_selection
```

Example:
```python
import EasyGA
import random


# Create the Genetic algorithm
ga = EasyGA.GA()

# Tournament implementation
ga.parent_selection_impl = EasyGA.Parent_Selection.Roulette.roulette_selection

# Run Everything
ga.evolve()

# Print the current population
ga.population.print_all()
```
# Crossover

# Mutation

# Survivor Selection

# Termination Point
These function are used to end the genetic algorithm at a given point.

### Generation based
The default used in EasyGA is generation based so no function is required to be called.
```python
self.termination_impl = EasyGA.Termination_Methods.generation_based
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
# Build your own
Explain how to build your own functions here.
