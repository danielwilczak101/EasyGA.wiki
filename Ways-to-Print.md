# Ways to Print
Functions that allow you to print the different parts of the population, chromosome, gene and different parameters like size, current generation etc.

```Python
ga.print_generation()  # Print the current generation
ga.print_best()        # Print the best chromosome in the population
ga.print_population()  # Print the current population
```

## Example
```Python
import EasyGA

# Create the Genetic algorithm
ga = EasyGA.GA()

while ga.active():
    # Evolve only a certain number of generations
    ga.evolve_generation(5)
    # Print the current generation
    ga.print_generation()
    # Print the best chromosome from that generations population
    ga.print_best()
    # If you want to show each population
    #ga.print_population()
    # To divide the print to make it easier to look at
    print('-'*75)
```
#### Output
```bash
Current Generation 	: 5
Best Chromosome 	: [7][6][5][1][7][5][2][5][7][7]
Best Fitness    	: 3
---------------------------------------------------------------------------
Current Generation 	: 10
Best Chromosome 	: [7][6][5][1][7][5][2][5][2][7]
Best Fitness    	: 3
---------------------------------------------------------------------------
Current Generation 	: 15
Best Chromosome 	: [7][6][5][2][7][5][2][5][7][5]
Best Fitness    	: 4
---------------------------------------------------------------------------
```