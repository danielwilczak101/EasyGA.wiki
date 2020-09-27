# Editing Parameters
There are plenty of parameters in EasyGA that can be altered for additional functionality

# Fitness Function
You can easily change the fitness function to any function you want, just define a user function:

```python
def user_def_fitness(chromosome):
    pass
```
Then set the ga.fitness_impl to your function:

```python
ga.fitness_impl = user_def_fitness
```
