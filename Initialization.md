## Initialization
This is the method that the initial population is made from.

```python
self.initialization_impl = EasyGA.Initialization_Methods.random_initialization
```

Example:
```python
import EasyGA
import random


# Create the Genetic algorithm
ga = EasyGA.GA()

# Initialization function.
self.initialization_impl = EasyGA.Initialization_Methods.random_initialization

# Run Everything
ga.evolve()
```

## Build your own
Explain how to build your own functions here.