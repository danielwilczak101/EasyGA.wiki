Here you can browse a couple of examples of EasyGa in action.
## Example 1
## Example 2
## Example 3

## Creating and displaying in the EasyGA framework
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

### How to create a gene, chromosome and population
```Python
#Creating a gene with no fitness
gene1 = ga.make_gene("Im a gene")
gene2 = ga.make_gene("Im also a gene")
#Creating a Chromosome with no genes
chromosome = ga.make_chromosome()
chromosome.add_gene(gene1)
chromosome.add_gene(gene2)
# Creating a populaiton
populaiton = ga.make_population()
populaiton.add_chromosome(chromosome)
# Print everything
print(gene1)
print(chromosome)
print(populaiton)
populaiton.print_all()
```
#### Output
```bash
[Im a gene]
[Im a gene][Im also a gene]
[Im a gene][Im also a gene]
Current population:
Chromosome - 0 [Im a gene][Im also a gene] / Fitness = None
```

