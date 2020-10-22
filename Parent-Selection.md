## Parent Selection
Parent selection chooses the best chromosomes to move on to the next generation.

```python
ga.parent_selection_impl = EasyGA.Parent_Selection.Rank.tournament
ga.parent_selection_impl = EasyGA.Parent_Selection.Fitness.roulette
```

EasyGA has a few built-in implementations of this method under `Parent_Selection`:
### Rank Selection
Rank selection chooses parents based on their fitness ranking in the population. The best chromosome has some chance of becoming a parent, then the second best chromosome has a smaller chance of becoming a parent, etc.

Tournament selection is one type of rank selection. Tournament selection runs multiple tournaments between chromosomes, where the winners have the best fitness. These chromosomes are selected for the next generation.


Set `ga.parent_selection_impl` with `Parent_Selection.Rank.tournament`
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

## Build your own
Explain how to build your own functions here.
