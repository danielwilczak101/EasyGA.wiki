## Termination Point
These function are used to end the genetic algorithm at a given point.

### Generation based
The default used in EasyGA is generation based so no function is required to be called.
```python
self.termination_impl = EasyGA.Termination_Methods.generation_based
```
Code:
```python
import EasyGA
import random

# Create the Genetic algorithm
ga = EasyGA.GA()

# End at generation 100
ga.generation_goal =  100

ga.evolve()

ga.population.print_all()
```

## Build your own
Explain how to build your own functions here.