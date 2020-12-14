## Problem

The [traveling salesman problem](https://en.wikipedia.org/wiki/Travelling_salesman_problem) is a famous computer science problem. The problem is to find the shortest path through a set of points. Although the problem is considered [NP-hard](https://en.wikipedia.org/wiki/NP-hardness), it is possible to find heuristic (estimated) solutions.

## Solution ([GitHub source code](https://github.com/SimpleArt/Traveling-Salesman-Problem-Using-EasyGA))

One strategy for estimating solutions is the nearest neighbor strategy, which adds on the nearest point repeatedly until all of the points are used up.

A similar but more efficient strategy would be to add points to the path randomly, but to insert them onto the path which adds as little as possible to the overall length of the path. We refer to this here as *greedy insertion*.

```python
def greedy_insertion(chromosome, insertion_data):
    # Insert genes in a random order
    random.shuffle(insertion_data)

    # Add one gene if chromosome is empty
    if len(chromosome) == 0 < len(insertion_data):
        chromosome.add_gene(insertion_data.pop())

    for gene in insertion_data:

        # Add each gene to the chromosome
        # at the index which minimizes the
        # amount of distance it adds to the
        # current path.
        # View the full code on the linked github below.
        pass

    return chromosome
```

Using EasyGA, these estimating strategies can be further refined. The implementation may be found [here](https://github.com/SimpleArt/Traveling-Salesman-Problem-Using-EasyGA).

This was done by interpreting the path as a sequence of genes in a chromosome.

```python
def chromosome_impl():
    """Randomly shuffle the data points."""

    random.shuffle(data)
    return data

ga.chromosome_impl = chromosome_impl
```

The standard permutation chromosome methods were applied.

```python
ga.permutation_chromosomes()
```

The fitness function is just the length of the path.

```python
# The distance between two genes
# View the full code on the github linked above.
dist = lambda gene_1, gene_2:\
    pass

# Fitness = distance traveling along the
# points in the chromosome in the given order.
ga.fitness_function_impl = lambda chromosome:\
    sum(
        dist(chromosome[i], chromosome[i-1])
        for i
        in range((0 if cycle_flag else 1), len(chromosome))
    )
```

The population was initialized by applying greedy insertion.

```python
@EasyGA.Initialization_Methods._chromosomes_to_population
def initialization_impl(ga):
    """Initialize population by making random chromosomes
    by starting with a random point and then picking
    out the nearest neighbor repeatedly."""

    return greedy_insertion(
        ga.make_chromosome([]),
        [
            ga.make_gene(pnt)
            for pnt
            in data
        ]
    )

ga.initialization_impl = initialization_impl
```

To improve the best path, the adapt population method was customized to create copies of the 1st, 3rd, and 5th best paths. 25% of their points were randomly removed and then re-inserted using greedy insertion.

```python
def adapt_population():
    """Adapt the population by optimizing the 1st, 3rd, and 4th chromosomes
    by removing 25% of their genes and reinserting them greedily."""

    # For the 1st, 3rd, and 5th chromosomes:
    for i in range(0, 5, 2):

        # Create a copy of the best chromosome
        chromosome = ga.make_chromosome(ga.population[i])

        # Randomly remove a random amount of the chromosome
        # View the full source code in the github linked above.
        pass

        # Replace the worst chromosomes
        # View the full source code in the github linked above.
        pass

# Custom adapt population method
ga.adapt_population = adapt_population
```

## Example / Usage

When running the provided code, several prompts are given.
- The number of desired dimensions must be an integer greater than or equal to 2. If 2 or 3 are used, plots are produced.
- The number of random points must be an integer greater than or equal to 2.
- The number of chromosomes must be an integer greater than or equal to 5. This represents how many paths are stored in genetic algorithm at any given moment.
- Whether a full cycle should be used or not must be True or False. This determines if the start and end points must be the same.
- The number of generations without change before stopping must be an integer greater than or equal to 1. If the best path found so far does not improve after that many generations in a row, the genetic algorithm will terminate.
- The adapt rate is a float between 0 and 1 which represents the probability that the greedy insertion method is reapplied. For example, an adapt rate of 0.1 will adapt every 10th generation.

In the worst case, the genetic algorithm is forcefully stopped after 10000 generations.

Example with 50 points:

```bash
Dimensions (note 2 or 3 are plottable) : 2
Number of points : 50
Number of chromosomes : 100
Full cycle? (True/False) : True
Number of generations without change before stopping : 100
Adapt rate : 0.1
```

Output:

![Traveling salesman problem example with 50 points](https://i.imgur.com/GjuKeSe.jpg)