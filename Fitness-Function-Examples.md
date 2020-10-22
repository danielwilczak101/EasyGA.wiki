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
Is it 5 - Output
```bash
Current population:
Chromosome - 0 [5][4][10][7][7][6][9][6][4][5] / Fitness = 2
Chromosome - 1 [5][4][10][7][7][6][7][6][4][5] / Fitness = 2
Chromosome - 2 [5][4][10][7][7][6][9][6][4][5] / Fitness = 2
Chromosome - 3 [5][4][10][7][7][6][9][6][4][5] / Fitness = 2
Chromosome - 4 [5][4][10][7][7][6][9][6][4][5] / Fitness = 2
Chromosome - 5 [5][4][10][7][7][6][9][6][4][5] / Fitness = 2
```


### Minimize 
