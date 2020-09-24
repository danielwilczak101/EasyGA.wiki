# How to navigate and display your built genetic algorithm


### How to show the current population
```Python
import EasyGA

# Create the Genetic algorithm
ga = EasyGA.GA()

# Creating the default initial population
ga.initialize()

# Printing the population
ga.population.print_all()
```

#### Output
```bash
Current population:
Chromosome - 0 [23][86][45][28][33][4][85][1][66][74][72][40][22][65][49][71][24][65][18][78] / Fitness = None
Chromosome - 1 [23][86][45][28][33][4][85][1][66][74][72][40][22][65][49][71][24][65][18][78] / Fitness = None
Chromosome - 2 [23][86][45][28][33][4][85][1][66][74][72][40][22][65][49][71][24][65][18][78] / Fitness = None
Chromosome - 3 [23][86][45][28][33][4][85][1][66][74][72][40][22][65][49][71][24][65][18][78] / Fitness = None
```
