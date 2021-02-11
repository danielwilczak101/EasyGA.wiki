There is two main ways to run your genetic algorithm:

### [Run the full Genetic Algorithm](https://github.com/danielwilczak101/EasyGA/wiki/Ways-to-Run#gaevolvenumber_of_generations-consider_termination)
ga.evolve is the the easiest method to run the full genetic algorithm the specified number of generations or until termination has been reached.
### [Run step by step](https://github.com/danielwilczak101/EasyGA/wiki/Ways-to-Run#while-gaactive-1)
While ga.active() allows a user to not run the entire genetic algorithm at once but step by step("generation by generation") and print or change anything within the termination window.

## ga.evolve(number_of_generations, consider_termination)
ga.evolve is the the easiest method to run the full genetic algorithm the specified number of generations or until termination if considered. If the number of generations is not specified, it runs indefinitely or until termination if considered. Of course this example only runs the default GA attributes so if you want to change them check out the [Basic Attributes](https://github.com/danielwilczak101/EasyGA/wiki/Basic-Setup#attributess) and [Advanced Attributes](https://github.com/danielwilczak101/EasyGA/wiki/Advanced-Attributes) section.
```Python
import EasyGA

# Create the Genetic algorithm
ga = EasyGA.GA()

# Evolve the whole genetic algorithm until termination has been reached
ga.evolve()

# Print out the current generation and the population
ga.print_generation()
ga.print_population()
```
#### Output
```bash
Current Generation      : 15
Current population:
Chromosome - 0 [7][4][4][5][3][5][5][8][3][7] / Fitness = 3
Chromosome - 1 [7][4][4][5][3][5][5][8][3][7] / Fitness = 3
Chromosome - 2 [7][4][4][5][3][5][5][8][3][7] / Fitness = 3
Chromosome - 3 [7][4][4][5][3][5][5][8][3][7] / Fitness = 3
Chromosome - 4 [7][2][4][5][3][5][5][8][3][7] / Fitness = 3
Chromosome - 5 [7][2][4][5][3][5][5][8][3][7] / Fitness = 3
Chromosome - 6 [5][8][8][6][10][10][5][7][2][7] / Fitness = 2
Chromosome - 7 [5][8][8][6][10][10][5][7][2][7] / Fitness = 2
Chromosome - 8 [5][8][8][6][10][10][5][7][2][7] / Fitness = 2
Chromosome - 9 [7][2][8][10][3][5][5][8][1][7] / Fitness = 2
```

## while ga.active():
While ga.active() allows a user to not run the entire genetic algorithm at once but step by step and print or change anything within the termination window. Some of the different things you can print while evolving can be found on the [Ways to print](https://github.com/danielwilczak101/EasyGA/wiki/Ways-to-Print) page.

```Python
import EasyGA

# Create the Genetic algorithm
ga = EasyGA.GA()

while ga.active():
    # Evolve only a certain number of generations
    ga.evolve(5)
    # Print the current generation
    ga.print_generation()
    # Print the best chromosome from that generations population
    ga.print_best_chromosome()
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

## Next Steps
  
See the different things you can do with your ga [Ways to Print](https://github.com/danielwilczak101/EasyGA/wiki/Ways-to-Print) and [Graph Data](https://github.com/danielwilczak101/EasyGA/wiki/Graph-Data)  

