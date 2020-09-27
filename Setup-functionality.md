## Fitness Function
You can easily change the fitness function to any function you want, just define a user function:

```python
def user_def_fitness(chromosome):
    pass
```
Then set the ga.fitness_impl to your function:

```python
ga.fitness_impl = user_def_fitness
```
## Editing Parameters
Also there are plenty of other parameters in EasyGA that can be altered for additional functionality:

```python
self.chromosome_impl
self.gene_impl
self.generations
self.chromosome_length
self.population_size
self.mutation_rate
```

