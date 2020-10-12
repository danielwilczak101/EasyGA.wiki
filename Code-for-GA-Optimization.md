Reference how the built in functions works to build your own.

 * [Initialization](https://github.com/danielwilczak101/EasyGA/wiki/Code-for-GA-Optimization#initialization)
   * [Random Initialization](https://github.com/danielwilczak101/EasyGA/wiki/Code-for-GA-Optimization#random-initialization) 
 * [Parent Selection](https://github.com/danielwilczak101/EasyGA/wiki/Code-for-GA-Optimization#parent-selection)
   * [Tournament with replacement](https://github.com/danielwilczak101/EasyGA/wiki/Code-for-GA-Optimization#tournament-with-replacement)
   * [Roulette parent selection](https://github.com/danielwilczak101/EasyGA/wiki/Code-for-GA-Optimization#roulette-parent-selection)  
 * [Crossover](https://github.com/danielwilczak101/EasyGA/wiki/Code-for-GA-Optimization#crossover)  
 * [Mutation](https://github.com/danielwilczak101/EasyGA/wiki/Code-for-GA-Optimization#mutation)  
 * [Survivor Selection](https://github.com/danielwilczak101/EasyGA/wiki/Code-for-GA-Optimization#survivor-selection)
   * [Remove Worst](https://github.com/danielwilczak101/EasyGA/wiki/Code-for-GA-Optimization#remove-worst)  
 * [Termination Point](https://github.com/danielwilczak101/EasyGA/wiki/Code-for-GA-Optimization#termination-point)  
   * [Generation Based](https://github.com/danielwilczak101/EasyGA/wiki/Code-for-GA-Optimization#generation-based)  
   * [Fitness Based](https://github.com/danielwilczak101/EasyGA/wiki/Code-for-GA-Optimization#fitness-based)  

# Initialization
The method that the initial population is made from.

### Random Initialization
Takes the initialization inputs and choreographs them to output the type of population with the given parameters.
```python
self.initialization_impl = Initialization_Methods.random_initialization
```
Code:
```python
def random_initialization(ga):
        # Create the population object
        population = create_population()

        # Fill the population with chromosomes
        for i in range(ga.population_size):
            chromosome = create_chromosome()
            #Fill the Chromosome with genes
            for j in range(ga.chromosome_length):
                # Using the chromosome_impl to set every index inside of the chromosome
                if ga.chromosome_impl != None:
                    # Each chromosome location is specified with its own function
                    chromosome.add_gene(create_gene(ga.chromosome_impl(j)))
                    # Will break if chromosome_length != len(lists) in domain
                elif ga.gene_impl != None:
                    function = ga.gene_impl[0]
                    chromosome.add_gene(create_gene(function(*ga.gene_impl[1:])))
                else:
                    #Exit because either were not specified
                    print("You did not specify any initialization constraints.")
            population.add_chromosome(chromosome)
        return population
```

# Parent Selection
Parent selection chooses the best chromosomes to move on to the next generation.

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

# Crossover

# Mutation

# Survivor Selection

### Remove Worst
Will bring all but the worst-performing chromosomes from the current generation.The exact number of chromosomes removed depends on how many offspring were generated by parent selection.

```python
self.survivor_selection_impl = Survivor_Selection.remove_worst
```
Code:
```python
def remove_worst(ga, next_population):
    iterator = 0
    # While the size of the next population is less than it should be (as determined by the user)
    while len(next_population.get_all_chromosomes()) < ga.population_size:
        # Add the best chromosome from the current population that hasn't already been brought over
        next_population.add_chromosome(ga.population.get_all_chromosomes()[iterator])
        iterator += 1
    return next_population
```

# Termination Point
These function are used to end the genetic algorithm at a given point.

### Generation Based
Generation based approach to terminate when the goal generation has been reached. The exact number of chromosomes removed depends on how many offspring were generated by parent selection.

```python
self.termination_impl = Termination_Methods.generation_based
```
Code:
```python
# A flag used to see if the generation has been met.
        status = True
        # If the current generation is greater then the goal send false to the flag.
        if(ga.current_generation > ga.generation_goal):
            status = False
        return status
```

### Fitness Based
Fitness based approach to terminate when the goal fitness has been reached
```python
self.termination_impl = Termination_Methods.fitness_based
```
Code:
```python
def fitness_based(ga):
        status = True
        if ga.population == None:
            return status
        for i in range(len(ga.population.get_all_chromosomes())):
            if(ga.population.get_all_chromosomes()[i].fitness >= ga.fitness_goal):
                status = False
                break
        return status
```
