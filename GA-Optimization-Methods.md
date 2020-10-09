## Parent Selection
Parent selection chooses the best chromosomes to move on to the next generation. 

EasyGA has a few built-in implementations of this method under Parent_Selection:
### Tournament Selection
Tournament Selection runs multiple tournaments between chromosomes, where the winners have the best fitness. These chromosomes are selected for the next generation.

This method takes just an 'EasyGA' object for parameters.
```python
ga.parent_selection_impl(ga)
```
You can set it as the '.parent_selection_impl' with 'Parent_Selection.Tournament.with_replacement'
```python
ga.parent_selection_impl = ga.Parent_Selection.Tournament.with_replacement
```
### Roulette Selection
Roulette Selection assigns each chromosome a relative probability based on their fitnesses. Then randomly selects one based on their probability.

This method takes just an 'EasyGA' object for parameters.
```python
ga.parent_selection_impl(ga)
```
You can set it as the '.parent_selection_impl' with 'Parent_Selection.Roulette.roulette_selection'
```python
ga.parent_selection_impl = ga.Parent_Selection.Roulette.roulette_selection
```
## Survivor Selection

## Crossover

## Mutation