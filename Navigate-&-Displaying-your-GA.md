# How to navigate and display your built genetic algorithm


### How to show the current population
```Python
import EasyGA

# Create the Genetic algorithm
ga = EasyGA.GA()

# Creating population
ga.initialize()

# Print the current population
ga.population.print_all()

```

#### Output
```bash
Current population:
Chromosome - 0 [16][28][85][46][73] / Fitness = None
Chromosome - 1 [93][52][84][3][97] / Fitness = None
Chromosome - 2 [58][72][43][24][18] / Fitness = None
Chromosome - 3 [59][86][9][13][36] / Fitness = None
```
