On this page you will find how the structure goes from generation->population->chromosome->gene.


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

#### Chromosome:
To get access to one individual chromosomes gene list inside the population.
```Python
# Get the first chromosome in the population
print(ga.population[0].gene_list)
# Get the first chromosome's fitness
print(ga.population[0].fitness)
```
Output:
```bash
[5][5][5][4][2][5][5][5][5][5]
8
```

#### Gene:
To get access to one individual gene inside a chromosome.
```Python
# Get first gene in the first chromosome of the population
print(ga.population[0].gene_list[0])
# Get the actual value of the first gene
print(ga.population[0].gene_list[0].value)
# The gene also has a fitness but this is normally not used
print(ga.population[0].gene_list[0].fitness)
```
Output:
```bash
[5]
5
None
```

Full Example:
```Python
import EasyGA

# Create the Genetic algorithm
ga = EasyGA.GA()

# Evolve the whole genetic algorithm until termination has been reached
ga.evolve()

print(ga.population)
print(ga.population[0].gene_list)
print(ga.population[0].fitness)
print(ga.population[0].gene_list[0])
print(ga.population[0].gene_list[0].value)
print(ga.population[0].gene_list[0].fitness)
```
Output:
```bash
Chromosome - 0 [5][5][5][5][5][5][5][5][5][5] / Fitness = 10
Chromosome - 1 [5][5][5][5][5][5][5][5][5][5] / Fitness = 10
Chromosome - 2 [5][5][5][5][5][5][5][5][5][5] / Fitness = 10
Chromosome - 3 [5][5][5][5][5][5][5][5][5][5] / Fitness = 10
Chromosome - 4 [5][5][5][5][5][5][5][5][5][5] / Fitness = 10
Chromosome - 5 [5][5][5][5][5][5][5][5][5][5] / Fitness = 10
Chromosome - 6 [5][5][5][5][5][5][5][5][5][10] / Fitness = 9
Chromosome - 7 [5][5][5][5][5][2][5][5][5][10] / Fitness = 8
Chromosome - 8 [5][5][3][9][8][5][5][5][5][8] / Fitness = 6
Chromosome - 9 [5][5][1][5][5][5][3][10][2][5] / Fitness = 6

[5, 5, 5, 5, 5, 5, 5, 5, 5, 5]
10
[5]
5
None
```