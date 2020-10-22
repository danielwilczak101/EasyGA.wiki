## Use for Parent Selection
Parent selection chooses the best chromosomes to move on to the next generation.

```python
ga.parent_selection_impl = EasyGA.Parent_Selection.Rank.tournament
ga.parent_selection_impl = EasyGA.Parent_Selection.Fitness.roulette
```

EasyGA has a few built-in implementations of this method under `Parent_Selection`:
### Rank Selection
Rank selection chooses parents based on their fitness ranking in the population. The best chromosome has some chance of becoming a parent, then the second best chromosome has a smaller chance of becoming a parent, etc.

Tournament selection is one type of rank selection. Tournament selection runs multiple tournaments between chromosomes, where the winners have the best fitness. These chromosomes are selected for the next generation.


Set `ga.parent_selection_impl` with `Parent_Selection.Rank.tournament`
```python
ga.parent_selection_impl = EasyGA.Parent_Selectio.Rank.tournament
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
### Tournament with replacement
Will make tournaments of size tournament_size and choose the winner (best fitness) from the tournament and use it as a parent for the next generation. The total number of parents selected is determined by parent_ratio, an attribute to the GA object.
```python
ga.parent_selection_impl = ga.Parent_Selection.Tournament.with_replacement
```
Code:
```python
def with_replacement(ga):
    tournament_size = int(len(ga.population.get_all_chromosomes())*ga.tournament_size_ratio)
    if tournament_size < 5:
        tournament_size = 5
    # Probability used for determining if a chromosome should enter the mating pool.
    selection_probability = ga.selection_probability
    
    # Repeat tournaments until the mating pool is large enough.
    while (len(ga.population.mating_pool) < len(ga.population.get_all_chromosomes())*ga.parent_ratio):
        # Generate a random tournament group and sort by fitness.
        tournament_group = ga.sort_by_best_fitness([random.choice(ga.population.get_all_chromosomes()) for n in range(tournament_size)])
        
        # For each chromosome, add it to the mating pool based on its rank in the tournament.
        for index in range(tournament_size):
            # Probability required is selection_probability * (1-selection_probability) ^ (tournament_size-index+1)
            # e.g. top ranked fitness has probability: selection_probability
            #   second ranked fitness has probability: selection_probability * (1-selection_probability)
            #   third  ranked fitness has probability: selection_probability * (1-selection_probability)^2
            # etc.
            if random.uniform(0, 1) < selection_probability * pow(1-selection_probability, index):
                ga.population.mating_pool.append(tournament_group[index])    
```
### Roulette parent selection
Roulette selection works based off of how strong the fitness is of the chromosomes in the population. The stronger the fitness the higher the probability that it will be selected. Using the example of a casino roulette wheel. Where the chromosomes are the numbers to be selected and the board size for those numbers are directly proportional to the chromosome's current fitness. Where the ball falls is a randomly generated number between 0 and 1.
```python
ga.parent_selection_impl = ga.Parent_Selection.Roulette.roulette_selection
```
Code:
```python
def roulette_selection(ga):
    total_fitness = sum(ga.population.chromosome_list[i].get_fitness() for i in range(len(ga.population.chromosome_list)))
    rel_fitnesses = []

    for chromosome in ga.population.chromosome_list:
        if (total_fitness != 0):
            rel_fitnesses.append(float(chromosome.fitness)/total_fitness)

    probability = [sum(rel_fitnesses[:i+1]) for i in range(len(rel_fitnesses))]

    while (len(ga.population.mating_pool) < len(ga.population.get_all_chromosomes())*ga.parent_ratio):
        rand_number = random.random()

        # Loop through the list of probabilities
        for i in range(len(probability)):
            # If the probability is greater than the random_number, then select that chromosome
            if (probability[i] >= rand_number):
                ga.population.mating_pool.append(ga.population.chromosome_list[i])
                # print (f'Selected chromosome : {i}')
                break
```

## Build your own
Explain how to build your own functions here.
