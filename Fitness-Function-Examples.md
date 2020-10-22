Here you can find multiple examples on how to create a fitness function with an associated gene or chromosome implementation. 

### The EasyGA Default
Gene Impl
```py
ga.gene_impl = lambda: random.randint(0, 10)
```
Fitness function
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
Full Example:
```py
# Create the Genetic algorithm
ga = EasyGA.GA()

ga.gene_impl = lambda: random.randint(0, 10)

ga.evolve()

print(f"Current Generation: {ga.current_generation}")
ga.population.print_all()
```

Output
```bash
Current population:
Chromosome - 0 [5][4][10][7][7][6][9][6][4][5] / Fitness = 2
Chromosome - 1 [5][4][10][7][7][6][7][6][4][5] / Fitness = 2
Chromosome - 2 [5][4][10][7][7][6][9][6][4][5] / Fitness = 2
Chromosome - 3 [5][4][10][7][7][6][9][6][4][5] / Fitness = 2
Chromosome - 4 [5][4][10][7][7][6][9][6][4][5] / Fitness = 2
Chromosome - 5 [5][4][10][7][7][6][9][6][4][5] / Fitness = 2
```


### Minimize the fitness sum
 
gene_impl
```py
ga.gene_impl = lambda: random.randint(0, 10)
```
Fitness function
```py
ga.fitness_function_impl = lambda chromosome: sum(gene.get_value() for gene in chromosome.get_gene_list())
```
Full Example
```py
# Create the Genetic algorithm
ga = EasyGA.GA()

# Create 25 chromosomes each with 10 genes and 200 generations
ga.population_size = 25
ga.chromosome_length = 10
ga.generation_goal = 200

# Create random genes from 0 to 10
ga.gene_impl = lambda: random.randint(0, 10)

# Minimize the sum of the genes
ga.fitness_function_impl = lambda chromosome: sum(gene.get_value() for gene in chromosome.get_gene_list())
ga.target_fitness_type = 'min'

ga.evolve()

print(f"Current Generation: {ga.current_generation}")
ga.population.print_all()
```
Output
```bash
Current Generation: 200
Current population:
Chromosome - 0 [0][0][0][0][0][0][0][0][0][0] / Fitness = 0
Chromosome - 1 [0][0][0][0][0][0][0][0][0][0] / Fitness = 0
Chromosome - 2 [0][0][0][0][0][0][0][0][0][0] / Fitness = 0
etc
```
