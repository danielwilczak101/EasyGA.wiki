## Use for Termination Point
These functions are used to end the genetic algorithm when certain criteria are met.

```python
import EasyGA

# Create the Genetic algorithm.
ga = EasyGA.GA()

# Built-in decorators for implementing custom crossover:
#@EasyGA.Termination_Methods._add_by_fitness_goal
#@EasyGA.Termination_Methods._add_by_generation_goal
#@EasyGA.Termination_Methods._add_by_tolerance_goal

# Built-in termination implementations:
ga.termination_impl = EasyGA.Termination_Methods.fitness_generation_tolerance  # default

# Run everything.
ga.evolve()
```

## Code for Termination Methods

Termination methods work by returning True if the ga should keep running and False if the ga should stop.

### Decorators

Decorators make it easier to write termination methods using the built-in attributes. EasyGA comes with several built-in decorators.

#### Add by Fitness Goal

Checks if a fitness goal has been reached, if a fitness goal has been set and the population has been initialized. This is done by comparing the best chromosome's fitness to the fitness goal based on the target fitness type (min or max). If the fitness goal has not been reached, other checks are run.

```python
@EasyGA.Termination_Methods._add_by_fitness_goal
```

Code:

```python
def _add_by_fitness_goal(termination_impl):
    """Adds termination by fitness goal to the method."""

    def new_method(ga):

        # If fitness goal is set, check it.
        if ga.fitness_goal is not None and ga.population is not None:

            # If minimum fitness goal reached, stop ga.
            if ga.target_fitness_type == 'min' and ga.population[0].fitness <= ga.fitness_goal:
                return False

            # If maximum fitness goal reached, stop ga.
            elif ga.target_fitness_type == 'max' and ga.population[0].fitness >= ga.fitness_goal:
                return False

        # Check other termination methods
        return termination_impl(ga)

    return new_method
```

#### Add by Generation Goal

Checks if a generation goal has been reached, if a generation goal has been set. This is done by checking if the current generation is greater than or equal to the generation goal. If not, other checks are run.

```python
@EasyGA.Termination_Methods._add_by_generation_goal
```

Code:

```python
def _add_by_generation_goal(termination_impl):
    """Adds termination by generation goal to the method."""

    def new_method(ga):

        # If generation goal is set, check it.
        if ga.generation_goal is not None and ga.current_generation >= ga.generation_goal:
            return False

        # Check other termination methods
        return termination_impl(ga)

    return new_method
```

#### Add by Tolerance Goal

Checks if a tolerance goal has been reached for the desired percent converged, if a tolerance goal is set. This is done by comparing the relative error between the fitness of the best chromosome and the fitness of the threshold chromosome. If the error is less than the tolerance goal, then the desired percent of the population has converged and the GA terminates. If not, other checks are run.

```python
@EasyGA.Termination_Methods._add_by_tolerance_goal
```

Code:

```python
def _add_by_tolerance_goal(termination_impl):
    """Adds termination by tolerance goal to the method."""

    def new_method(ga):

        # If tolerance is set, check it.
        if ga.tolerance_goal is not None and ga.population is not None:
            best_fitness = ga.population[0].fitness
            threshhold_fitness = ga.population[round(ga.percent_converged*len(ga.population))].fitness
            tol = ga.tolerance_goal * (1 + abs(best_fitness))

            # Terminate if the specified amount of the population has converged to the specified tolerance
            if abs(best_fitness - threshhold_fitness) < tol:
                return False

        # Check other termination methods
        return termination_impl(ga)

    return new_method
```

### Termination Methods

#### Fitness Generation Tolerance

Terminates if any of the goals are met. Otherwise it keeps running.

```python
@EasyGA.Termination_Methods.fitness_generation_tolerance
```

```python
@_add_by_fitness_goal
@_add_by_generation_goal
@_add_by_tolerance_goal
def fitness_generation_tolerance(ga):
    """Terminate GA when any of the
    - fitness,
    - generation, or
    - tolerance
    goals are met."""

    return True
```
