If the fitness is to be maximized, which is also the default setting, then use any of the following:

```python
ga.target_fitness_type = 'max'
```

#### The EasyGA default fitness function
The default fitness function for EasyGA is rather simple. Lets see if we can make the chromosome all 5's. For example the best chromosome would be: [5,5,5,5,5,5,5,5,5,5] which would give you a fitness of 10! 

```py
def is_it_5(chromosome):
        """A very simple case test function - If the chromosomes gene value is a 5 add one
         to the chromosomes overall fitness value."""
        # Overall fitness value
        fitness = 0
        # For each gene in the chromosome
        for gene in chromosome.gene_list:
            # Check if its value = 5
            if(gene.value == 5):
                # If its value is 5 then add one to
                # the overal fitness of the chromosome.
                fitness += 1
                
        return fitness
```
#### Full Example:
```py
import EasyGA
import random

# Create the Genetic algorithm
ga = EasyGA.GA()

def is_it_5(chromosome):
        """A very simple case test function - If the chromosomes gene value is a 5 add one
         to the chromosomes overall fitness value."""
        # Overall fitness value
        fitness = 0
        # For each gene in the chromosome
        for gene in chromosome.gene_list:
            # Check if its value = 5
            if(gene.value == 5):
                # If its value is 5 then add one to
                # the overal fitness of the chromosome.
                fitness += 1
                
        return fitness

ga.fitness_function_impl = is_it_5

# Create random genes from 0 to 10
ga.gene_impl = lambda: random.randint(0, 10)

ga.evolve()

# Print your default genetic algorithm
ga.print_generation()
ga.print_population()
```

Output
```bash
Current Generation: 15
Current population:
Chromosome - 0 [10][5][9][5][5][3][9][4][5][3] / Fitness = 4
Chromosome - 1 [10][5][9][5][5][3][9][4][5][3] / Fitness = 4
Chromosome - 2 [10][5][9][5][5][3][9][9][5][3] / Fitness = 4
Chromosome - 3 [10][5][9][5][5][3][9][4][5][3] / Fitness = 4
etc
```

# Build your own fitness function

You can easily change the fitness function to any function you want. A list of [example fitness functions](https://github.com/danielwilczak101/EasyGA/wiki/Fitness-Function-Examples) can be found on the example fitness functions page. To define a user fitness function:

```python
def user_def_fitness(chromosome):
    pass
```

Then set the ga.fitness_impl to your function:

```python
ga.fitness_function_impl = user_def_fitness
```

## Next Steps
See the different ways to run your ga  [Ways to Run](https://github.com/danielwilczak101/EasyGA/wiki/Ways-to-Run)  

See the different things you can print [Ways to Print](https://github.com/danielwilczak101/EasyGA/wiki/Ways-to-Print)  

See the different ways to graph your ga  [Graph Data](https://github.com/danielwilczak101/EasyGA/wiki/Graph-Data)  

