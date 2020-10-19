* [Initialization](https://github.com/danielwilczak101/EasyGA/wiki/Using-Built-In-GA-Optimization-Methods#initialization) - How the initial population is created.  
* [Parent Selection](https://github.com/danielwilczak101/EasyGA/wiki/Using-Built-In-GA-Optimization-Methods#parent-selection) - How the parents are selected for crossover.  
  * [Rank Selection](https://github.com/danielwilczak101/EasyGA/wiki/Using-Built-In-GA-Optimization-Methods#rank-selection) 
  * [Fitness Selection](https://github.com/danielwilczak101/EasyGA/wiki/Using-Built-In-GA-Optimization-Methods#fitness-selection) 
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
ga.parent_selection_impl = EasyGA.Parent_Selection.Rank.tournament
ga.parent_selection_impl = EasyGA.Parent_Selection.Fitness.roulette
```

EasyGA has a few built-in implementations of this method under `Parent_Selection`:
### Rank Selection
Rank selection chooses parents based on their fitness ranking in the population. The best chromosome has some chance of becoming a parent, then the second best chromosome has a smaller chance of becoming a parent, etc.

Tournament selection is one type of rank selection. Tournament selection runs multiple tournaments between chromosomes, where the winners have the best fitness. These chromosomes are selected for the next generation.


Set `ga.parent_selection_impl` with `Parent_Selection.Rank.tournament` **(tournament selection is a type of rank selection)**
```python
ga.parent_selection_impl = EasyGA.Parent_Selectio.Rank.tournament
```
Example:
```python
import EasyGA
import random


# Create the Genetic algorithm
ga = EasyGA.GA()

# Rank implementation
ga.parent_selection_impl = EasyGA.Parent_Selection.Rank.tournament

# Run Everything
ga.evolve()

# Print the current population
ga.population.print_all()
```
### Fitness Selection
Fitness selection chooses parents based on their fitness values. For example, if chromosome A has double the fitness of chromosome B, it might be selected as a parent twice as often.

Roulette selection is one type of fitness selection. Roulette selection assigns each chromosome a relative probability based on their fitness values. Then randomly selects one based on their probability.

You can set it as the `.parent_selection_impl` with `Parent_Selection.Fitness.roulette`
```python
ga.parent_selection_impl = EasyGA.Parent_Selection.Fitness.roulette
```

Example:
```python
import EasyGA
import random


# Create the Genetic algorithm
ga = EasyGA.GA()

# Tournament implementation
ga.parent_selection_impl = EasyGA.Parent_Selection.Fitness.roulette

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
