## Problem

The [traveling salesman problem](https://en.wikipedia.org/wiki/Travelling_salesman_problem) is a famous computer science problem. The problem is to find the shortest path through a set of points. Although the problem is considered [NP-hard](https://en.wikipedia.org/wiki/NP-hardness), it is possible to find heuristic (estimated) solutions.

## Solution

For example, the nearest neighbor strategy tends to be better than following a random path. This strategy is done by starting at a random point and then traveling to the nearest point not on the path yet until the whole path is made. Although this strategy is simple and may seem to work, it does not always manage to find the shortest path.

Using EasyGA, the traveling salesman problem may be heuristically solved. The implementation may be found [here](https://github.com/SimpleArt/Traveling-Salesman-Problem-Using-EasyGA).

This was done by interpreting the path as a sequence of genes in a chromosome.

```python
def chromosome_impl():
    """Randomly shuffle the data points."""

    new_data = list(data)
    random.shuffle(new_data)
    return new_data

ga.chromosome_impl = chromosome_impl
```

The standard permutation chromosome methods were applied.

```python
ga.permutation_chromosomes()
```

To improve the speed of the genetic algorithm on short segments, the nearest neighbor strategy is used for the population initialization and the adapt population method.

## Example / Usage

When running the provided code, several prompts are given.
- The number of desired dimensions must be an integer greater than or equal to 2. If 2 or 3 are used, plots are produced.
- The number of random points must be an integer greater than or equal to 2.
- The number of chromosomes must be an integer greater than or equal to 5. This represents how many paths are stored in genetic algorithm at any given moment.
- Whether a full cycle should be used or not must be True or False. This determines if the start and end points must be the same.
- The number of generations without change before stopping must be an integer greater than or equal to 1. If the best path found so far does not improve after that many generations in a row, the genetic algorithm will terminate.

The population size used is proportional to the number of points given. In the worst case, the genetic algorithm stops after 1000 generations.

```bash
Dimensions (note 2 or 3 are plottable) : 2
Number of points : 15
Number of chromosomes : 150
Full cycle? (True/False) : False
Number of generations without change before stopping : 200
```

Output:

![Traveling salesman problem example](https://i.imgur.com/WIf3hlI.jpg)