<img height="300px" align="left" src="https://github.com/danielwilczak101/EasyGA/blob/media/images/parent_selection.png" />

Parent selection is the process responsible for choosing chromosomes to add to the mating pool, which will be used to create the next generation.

<p>
* [Use for Parent Selection](https://github.com/danielwilczak101/EasyGA/wiki/Initialization#use-for-initialization). 
* [Code for Parent Selection](https://github.com/danielwilczak101/EasyGA/wiki/Initialization#code-for-initialization). 
* [Methods](https://github.com/danielwilczak101/EasyGA/wiki/Initialization#methods). 
    * [Rank Selection](https://github.com/danielwilczak101/EasyGA/wiki/Parent-Selection#rank-selection). 
      * [Tournament](https://github.com/danielwilczak101/EasyGA/wiki/Parent-Selection#tournament)
    * [Fitness Selection](https://github.com/danielwilczak101/EasyGA/wiki/Parent-Selection#fitness-selection).
      * [Roulette](https://github.com/danielwilczak101/EasyGA/wiki/Parent-Selection#roulette) 
    * [Stochastic](https://github.com/danielwilczak101/EasyGA/wiki/Parent-Selection#stochastic). 
* [Build your own](https://github.com/danielwilczak101/EasyGA/wiki/Parent-Selection#build-your-own). 
</p>


<br />
<br />
<br />
<br />
<br />


## Use for Parent Selection
Parent selection chooses the chromosomes used to produce new chromosomes.

```python
import EasyGA

# Create the Genetic algorithm.
ga = EasyGA.GA()

# Built-in decorators for implementing custom parent selection:
#@EasyGA.Parent_Selection._check_selection_probability
#@EasyGA.Parent_Selection._check_positive_fitness
#@EasyGA.Parent_Selection._ensure_sorted

# Built-in parent selection implementations:
ga.parent_selection_impl = EasyGA.Parent_Selection.Rank.tournament  # Default
#ga.parent_selection_impl = EasyGA.Parent_Selection.Fitness.roulette
#ga.parent_selection_impl = EasyGA.Parent_Selection.Fitness.stochastic

# Run everything.
ga.evolve()
```

## Code for Parent Selection
Parent selection works by selecting parents from the population and adding them to the mating pool. This may be done by three methods:

1. Use `ga.population.set_parent(index)` to add the indexed chromosome from the population to the mating pool.
2. Use `ga.population.add_parent(chromosome)` to add the chromosome to the mating pool.
3. Directly changing `ga.population.mating_pool`.

### Decorators
Decorators make it easier to write parent selection methods. EasyGA comes with several built-in decorators.

#### Check Selection Probability
Checks to make sure the selection probability is between 0 and 1 before running the selection method. Throws an error otherwise.

```python
@EasyGA.Parent_Selection._check_selection_probability
```

Code:

```python
def _check_selection_probability(selection_method):
    """Raises an exception if the selection_probability
    is not between 0 and 1. Otherwise runs the selection
    method.
    """

    def new_method(ga):
        if 0 < ga.selection_probability < 1:
            selection_method(ga)
        else:
            raise Exception("Selection probability must be between 0 and 1 to select parents.")

    return new_method
```

#### Check Positive Fitness
Checks to make sure the (converted) fitness values are not negative and not all 0 before running. Throws an error otherwise. Useful for selection methods based on the fitness value of a chromosome.

```python
@EasyGA.Parent_Selection._check_positive_fitness
```

Code:

```python
def _check_positive_fitness(selection_method):
    """Raises an exception if the population contains a
    chromosome with negative fitness. Otherwise runs
    the selection method.
    """

    def new_method(ga):
        if ga.get_chromosome_fitness(0) > 0 and ga.get_chromosome_fitness(-1) >= 0:
            selection_method(ga)
        else:
            raise Exception("Converted fitness values must be all positive. Consider using rank selection instead.")

    return new_method
```

#### Ensure Sorted
Sorts the population by fitness before running.

```python
@EasyGA.Parent_Selection._ensure_sorted
```

Code:

```python
def _ensure_sorted(selection_method):
    """Sorts the population by fitness
    and then runs the selection method.
    """

    def new_method(ga):
        ga.population.sort_by_best_fitness(ga)
        selection_method(ga)

    return new_method
```

## Methods

### Rank Selection
Rank selection chooses parents based on their fitness ranking in the population. The best chromosome has some chance of becoming a parent, then the second best chromosome has a smaller chance of becoming a parent, etc., regardless of how close or far the fitness values are from each other.

#### Tournament
Tournament selection is one type of rank selection. Tournament selection runs multiple tournaments between chromosomes, where the winners have the best fitness. These chromosomes are selected for the next generation.

```python
ga.parent_selection_impl = EasyGA.Parent_Selection.Rank.tournament
```

Code:

```python
@_check_selection_probability
@_ensure_sorted
def tournament(ga):
    """
    Will make tournaments of size tournament_size and choose the winner (best fitness) 
    from the tournament and use it as a parent for the next generation. The total number 
    of parents selected is determined by parent_ratio, an attribute to the GA object.
    """

    # Choose the tournament size.
    # Use no less than 5 chromosomes per tournament.
    tournament_size = int(len(ga.population)*ga.tournament_size_ratio)
    if tournament_size < 5:
        tournament_size = min(5, len(ga.population))

    # Repeat tournaments until the mating pool is large enough.
    while True:

        # Generate a random tournament group and sort by fitness.
        tournament_group = sorted(random.sample(
            range(len(ga.population)),
            k = tournament_size
        ))

        # For each chromosome, add it to the mating pool based on its rank in the tournament.
        for index in range(tournament_size):

            # Probability required is selection_probability * (1-selection_probability) ^ index
            # e.g. top ranked fitness has probability: selection_probability
            #   second ranked fitness has probability: selection_probability * (1-selection_probability)
            #   third  ranked fitness has probability: selection_probability * (1-selection_probability)^2
            # etc.
            if random.random() < ga.selection_probability * pow(1-ga.selection_probability, index):
                ga.population.set_parent(tournament_group[index])

                # Stop tournament selection if enough parents are selected
                if len(ga.population.mating_pool) >= len(ga.population)*ga.parent_ratio:
                    return
```

### Fitness Selection
Fitness selection chooses parents based on their fitness values. For example, if chromosome A has double the fitness of chromosome B, it might be selected as a parent twice as often. These methods usually require positive (converted) fitness values.

#### Roulette

Roulette selection is one type of fitness selection. Roulette selection assigns each chromosome a relative probability based on their fitness values. Then randomly selects one based on their probability by dividing the fitness of each chromosome by the sum of all (converted) fitnesses.

```python
ga.parent_selection_impl = EasyGA.Parent_Selection.Fitness.roulette
```

Code:

```python
@_check_selection_probability
@_ensure_sorted
@_check_positive_fitness
def roulette(ga):
    """Roulette selection works based off of how strong the fitness is of the
    chromosomes in the population. The stronger the fitness the higher the probability
    that it will be selected. Using the example of a casino roulette wheel.
    Where the chromosomes are the numbers to be selected and the board size for
    those numbers are directly proportional to the chromosome's current fitness. Where
    the ball falls is a randomly generated number between 0 and 1.
    """

    # The sum of all the fitnessess in a population
    fitness_sum = sum(
        ga.get_chromosome_fitness(index)
        for index
        in range(len(ga.population))
    )

    # A list of ranges that represent the probability of a chromosome getting chosen
    probability = [ga.selection_probability]

    # The chance of being selected increases incrementally
    for index in range(len(ga.population)):
        probability.append(probability[-1]+ga.get_chromosome_fitness(index)/fitness_sum)

    probability = probability[1:]

    # Loops until it reaches a desired mating pool size
    while (len(ga.population.mating_pool) < len(ga.population)*ga.parent_ratio):

        # Spin the roulette
        rand_number = random.random()

        # Find where the roulette landed.
        for index in range(len(probability)):
            if (probability[index] >= rand_number):
                ga.population.set_parent(index)
                break
```

#### Stochastic

Stochastic selection is another type of fitness selection. Stochastic selection assigns each chromosome a relative probability based on their fitness values. Then randomly selects one based on their probability by dividing by the largest (converted) fitness. Its advantage over roulette selection is it tends to be faster because it does not have to search for the chromosome the roulette lands on but rather runs individual roulettes for random chromosomes.

```python
ga.parent_selection_impl = EasyGA.Parent_Selection.Fitness.stochastic
```

Code:

```python
@_check_selection_probability
@_ensure_sorted
@_check_positive_fitness
def stochastic(ga):
    """Stochastic roulette selection works based off of how strong the fitness is of the
    chromosomes in the population. The stronger the fitness the higher the probability
    that it will be selected. Instead of dividing the fitness by the sum of all fitnesses
    and incrementally increasing the chance something is selected, the stochastic method
    just divides by the highest fitness and selects randomly."""

    max_fitness = ga.get_chromosome_fitness(0)

    # Loops until it reaches a desired mating pool size
    while (len(ga.population.mating_pool) < len(ga.population)*ga.parent_ratio):

        # Selected chromosome
        index = random.randrange(len(ga.population))

        # Probability of becoming a parent is fitness/max_fitness
        if random.uniform(ga.selection_probability, 1) < ga.get_chromosome_fitness(index)/max_fitness:
            ga.population.set_parent(index)
```

## Build your own
There are many parent selection methods in the literature, some of which may work better or faster for a specific problem than the provided built-in methods. For example, it may be fine to simply select half of the mating pool as the best chromosomes in the population and the other half to be random chromosomes.

The built-in decorators allow for easy checking of certain parameters before running the parent selection method. To write your own parent selection method, add selected chromosomes to the mating pool. This may be done by three methods:

1. Use `ga.population.set_parent(index)` to add the indexed chromosome from the population to the mating pool.
2. Use `ga.population.add_parent(chromosome)` to add the chromosome to the mating pool.
3. Directly changing `ga.population.mating_pool`.

Example:

Using the example above with half of the mating pool as the best chromosomes in the population and the other half to be random chromosomes.

```python
from math import ceil
import EasyGA

# Create the Genetic algorithm.
ga = EasyGA.GA()

# Custom implementation of the parent selection method.
@EasyGA.Parent_Selection._ensure_sorted
def parent_selection_impl(ga):
    mating_pool_size = ceil(len(ga.population)*ga.parent_ratio)
    ga.population.mating_pool = ga.population[:mating_pool_size//2]  # Select the best half
    for _ in range((mating_pool_size+1)//2):  # Select the random half
        ga.population.add_parent(random.choice(ga.population))  # Random chromosome from the population

# Setting the parent selection method.
ga.parent_selection_impl = parent_selection_impl

# Run everything.
ga.evolve()
```
