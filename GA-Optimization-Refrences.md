Reference how the built in functions works to build your own.

# Parent Selection
Parent selection chooses the best chromosomes to move on to the next generation. 

### Tournament with replacement
EXPLAIN WHAT THIS USES TO WORK
```python
ga.parent_selection_impl = ga.Parent_Selection.Tournament.with_replacement
```
Code:
```python
        def with_replacement(ga):
            tournament_size = int(len(ga.population.get_all_chromosomes())*ga.parent_ratio/10)
            if tournament_size < 3:
                tournament_size = int(len(ga.population.get_all_chromosomes())*ga.parent_ratio/3)
            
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
                    if random.uniform(0, 1) < selection_probability * pow(1-selection_probability, index+1):
                        ga.population.mating_pool.append(tournament_group[index])
```

# Survivor Selection

# Crossover

# Mutation

