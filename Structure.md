On this page you will find how the structure goes from population to chromosome and finally gene.


### Each generation is its own population.
For each example we are going to use the standard EasyGA example to show each section of a generation.

```Python
import EasyGA

# Create the Genetic algorithm
ga = EasyGA.GA()

# Evolve the whole genetic algorithm until termination has been reached
ga.evolve()
```

#### Population:
To get access to the population we can just use the ga.population object.
```Python
print(ga.population)
```
Output:
```bash
Chromosome - 0 [5][5][5][4][2][5][5][5][5][5] / Fitness = 8
Chromosome - 1 [5][5][5][4][2][5][5][5][5][5] / Fitness = 8
Chromosome - 2 [5][5][5][4][2][5][5][5][5][5] / Fitness = 8
Chromosome - 3 [5][5][5][4][2][5][5][5][5][5] / Fitness = 8
Chromosome - 4 [5][5][5][4][2][5][5][5][5][2] / Fitness = 7

etc
```

To get access to one individual chromosome inside the population.
```Python
# Get the first chromosome in the population
print(ga.population[0])
# Get the first chromosome's fitness
print(ga.population[0].fitness)
```
Output:
```bash
[5][5][5][4][2][5][5][5][5][5]
8
```

#### Chromosome:


#### Gene: