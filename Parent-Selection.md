## Use for Parent Selection
Parent selection chooses the best chromosomes to move on to the next generation.

```python
ga.parent_selection_impl = EasyGA.Parent_Selection.Rank.tournament
ga.parent_selection_impl = EasyGA.Parent_Selection.Fitness.roulette
ga.parent_selection_impl = EasyGA.Parent_Selection.Fitness.stochastic
```

EasyGA has a few built-in implementations of this method under `Parent_Selection`:
### Rank Selection
Rank selection chooses parents based on their fitness ranking in the population. The best chromosome has some chance of becoming a parent, then the second best chromosome has a smaller chance of becoming a parent, etc.

Tournament selection is one type of rank selection. Tournament selection runs multiple tournaments between chromosomes, where the winners have the best fitness. These chromosomes are selected for the next generation.


Set `ga.parent_selection_impl` with `Parent_Selection.Rank.tournament`
```python
ga.parent_selection_impl = EasyGA.Parent_Selection.Rank.tournament
```
Example:
```python
import EasyGA
import random


# Create the Genetic algorithm
ga = EasyGA.GA()

# Rank implementation
ga.parent_selection_impl = EasyGA.Parent_Selection.Rank.tournament

# Run Everything
ga.evolve()

# Print the current population
ga.population.print_all()
```
### Fitness Selection
Fitness selection chooses parents based on their fitness values. For example, if chromosome A has double the fitness of chromosome B, it might be selected as a parent twice as often.

Roulette selection is one type of fitness selection. Roulette selection assigns each chromosome a relative probability based on their fitness values. Then randomly selects one based on their probability.

You can set it as the `.parent_selection_impl` with `Parent_Selection.Fitness.roulette`
```python
ga.parent_selection_impl = EasyGA.Parent_Selection.Fitness.roulette
```

Example:
```python
import EasyGA
import random


# Create the Genetic algorithm
ga = EasyGA.GA()

# Tournament implementation
ga.parent_selection_impl = EasyGA.Parent_Selection.Fitness.roulette

# Run Everything
ga.evolve()

# Print the current population
ga.population.print_all()
```

## Code for Parent Selection
### Tournament Selection
Will make tournaments of size `tournament_size` and choose parents with probabilities based on their ranking in the tournament and `ga.selection_probability`. The total number of parents selected is determined by `ga.parent_ratio`.
```python
ga.parent_selection_impl = ga.Parent_Selection.Rank.tournament
```
Code:
```python

def tournament(ga):

    # Error if can't select parents
    if ga.selection_probability <= 0:
        print("Selection probability must be greater than 0 to select parents.")
        return

    # Make sure the population is sorted by fitness
    ga.population.sort_by_best_fitness(ga)

    # Choose the tournament size.
    # Use no less than 5 chromosomes per tournament.
    tournament_size = int(ga.population.size()*ga.tournament_size_ratio)
    if tournament_size < 5:
        tournament_size = 5

    # Repeat tournaments until the mating pool is large enough.
    while (len(ga.population.get_mating_pool()) < ga.population.size()*ga.parent_ratio):

        # Generate a random tournament group and sort by fitness.
        tournament_group = sorted([random.randint(0, ga.population.size()-1) for n in range(tournament_size)])

        # For each chromosome, add it to the mating pool based on its rank in the tournament.
        for index in range(tournament_size):

            # Probability required is selection_probability * (1-selection_probability) ^ index
            # e.g. top ranked fitness has probability: selection_probability
            #   second ranked fitness has probability: selection_probability * (1-selection_probability)
            #   third  ranked fitness has probability: selection_probability * (1-selection_probability)^2
            # etc.
            if random.uniform(0, 1) < ga.selection_probability * pow(1-ga.selection_probability, index):
                ga.population.set_parent(tournament_group[index])

                # Stop if parent ratio reached
                if len(ga.population.get_mating_pool()) >= ga.population.size()*ga.parent_ratio:
                    break 
```
### Roulette Parent Selection
Roulette selection works based off of how strong the fitness is of the chromosomes in the population. The stronger the fitness the higher the probability that it will be selected. Using the example of a casino roulette wheel. Where the chromosomes are the numbers to be selected and the board size for those numbers are directly proportional to the chromosome's current fitness. Where the ball falls is a randomly generated number between 0 and 1.
```python
ga.parent_selection_impl = ga.Parent_Selection.Fitness.roulette
```
Code:
```python
def roulette(ga):

    # Make sure the population is sorted by fitness
    ga.population.sort_by_best_fitness(ga)

    # Error if can't select parents
    if ga.selection_probability <= 0:
        print("Selection probability must be greater than 0 to select parents.")
        return

    # Error if not all chromosomes has positive fitness
    if (ga.get_chromosome_fitness(0) == 0 or ga.get_chromosome_fitness(-1) < 0):
        print("Error using roulette selection, all fitnesses must be positive.")
        print("Consider using stockastic roulette selection or tournament selection.")
        return

    # The sum of all the fitnessess in a population
    fitness_sum = sum(ga.get_chromosome_fitness(index) for index in range(ga.population.size()))

    # A list of ranges that represent the probability of a chromosome getting chosen
    probability = [ga.selection_probability]

    # The chance of being selected increases incrementally
    for index in range(ga.population.size()):
        probability.append(probability[-1]+ga.get_chromosome_fitness(index)/fitness_sum)

    probability = probability[1:]

    # Loops until it reaches a desired mating pool size
    while (len(ga.population.get_mating_pool()) < ga.population.size()*ga.parent_ratio):

        # Spin the roulette
        rand_number = random.random()

        # Find where the roulette landed.
        for index in range(len(probability)):
            if (probability[index] >= rand_number):
                ga.population.set_parent(index)
                break
```

## Build your own
Explain how to build your own functions here.
