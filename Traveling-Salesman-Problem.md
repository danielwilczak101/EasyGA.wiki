## Problem

The [traveling salesman problem](https://en.wikipedia.org/wiki/Travelling_salesman_problem) is a famous computer science problem. The problem is to find the shortest path through a set of points. Although the problem is considered [NP-hard](https://en.wikipedia.org/wiki/NP-hardness), it is possible to find heuristic (estimated) solutions.

## Solution ([GitHub source code](https://github.com/SimpleArt/Traveling-Salesman-Problem-Using-EasyGA))

One strategy for estimating solutions is the nearest neighbor strategy, which adds on the nearest point repeatedly until all of the points are used up.

A similar but more efficient strategy would be to add points to the path randomly, but to insert them onto the path which adds as little as possible to the overall length of the path. We refer to this here as *greedy insertion*.

```python
def greedy_insertion(chromosome, insertion_data):
    # Insert genes in a random order
    random.shuffle(insertion_data)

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

The crossover of two chromosomes was done by extracting segments of the paths they shared and then greedily inserting the remaining points.

```python
def crossover(ga, parent_1, parent_2, *args):
    # Setup
    # View full code on the linked github above.
    pass

    # Check each gene from parent 1 in reversed order
    # so that removing unmatched genes from the child
    # does not cause re-indexing issues and becomes
    # more efficient by potentially reducing the
    # number of elements in the list being shifted by
    # each gene removal.
    for i in range([2, 0][int(cycle_flag)], len(parent_1)):

        # Find parent_1[i-1] in parent_2 and check if its surrounded by the same points
        # View full code on the linked github above.
        pass

        # If genes match, add it to the child
        if cond_1 or cond_2:
            child.add_gene(genes_1[1])

        # If genes don't match, remove them
        else:
            removed_genes.append(genes_1[1])

    # Insert all of the removed points.
    return greedy_insertion(
        child,
        removed_genes
    )
```

To mutate a chromosome, points were removed and then greedily inserted back.

```python
def mutate(ga, chromosome):
    """Mutate a chromosome by randomly removing genes and re-inserting them."""

    # Randomly remove genes
    removed_genes = [
        chromosome.remove_gene(index)
        for index
        in sorted(
            random.sample(range(len(chromosome)), ceil(ga.gene_mutation_rate*len(chromosome))),
            reverse = True
        )
    ]

    # Reinsert genes
    greedy_insertion(
        chromosome,
        removed_genes
    )
```

Additionally, a custom adapt population method was used to occasionally check for possible improvements. Particularly, the [two-and-a-half-opt method](https://en.wikipedia.org/wiki/Travelling_salesman_problem#Heuristic_and_approximation_algorithms) was used.

## Example / Usage

Example with 200 points: [View full results here](https://imgur.com/a/yFamYg4)

<img height="300px" align="left" src="https://i.imgur.com/eMsFpNh.png" />

<img height="300px" align="left" src="https://i.imgur.com/fUodcvS.png" />

<img height="300px" align="left" src="https://i.imgur.com/OtFMzIT.png" />

<img height="300px" align="left" src="https://i.imgur.com/mj8JqCS.png" />
