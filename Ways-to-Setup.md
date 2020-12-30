EasyGA offers 3 main ways to setup your GA. To setup your GA, one of the following may be used:

- Set attributes after initialization: **simple usage**, especially for built-in methods.
- Inherit GA and define your own methods: **advanced usage**, especially for custom methods.
- Set attributes during initialization: **advanced usage**, especially for creating GA objects within expressions.

## Set Attributes After Initialization

This method of setting up your GA object is recommended if you are only using built-in methods or very simple methods. For more advanced custom usage, consider using inheritance.

First, initialize your GA object:
```python
from EasyGA import *
ga = GA()
```

Then set your own attributes:
```python
ga.chromosome_length = 20

# Using a built-in parent selection method
ga.parent_selection_impl = Parent_Selection.Rank.stochastic_arithmetic
```

Note when defining your own methods: The backend of EasyGA supports referencing self in methods. If the first parameter of your method is `self` or `ga`, then a reference of the GA object being used is automatically passed in. Otherwise it is not.

```python
# Recommended method:
# Referencing ga object through self parameter
def my_survivor_selection_impl(self):
    """Adds the best half of the population to the next population."""
    self.population.append_children(self.population[:len(self.population)//2])

ga.survivor_selection_impl = my_survivor_selection_impl


# Recommended method:
# Naming self as ga
def my_survivor_selection_impl(ga):
    """Adds the best half of the population to the next population."""
    ga.population.append_children(ga.population[:len(ga.population)//2])

ga.survivor_selection_impl = my_survivor_selection_impl


# Not recommended method:
# Referencing ga object globally
def my_survivor_selection_impl():
    """Adds the best half of the population to the next population."""
    ga.population.append_children(ga.population[:len(ga.population)//2])

ga.survivor_selection_impl = my_survivor_selection_impl
```

For defining custom methods, we recommend using inheritance instead.

## Using Inheritance

Inheriting GA will allow you to overload with your own custom methods, which is what this approach is especially meant for.

```python
from EasyGA import *
import random


class My_GA(GA):
    """Custom GA setup."""

    def __init__(self):
        """Custom initialization."""

        # Use standard setup
        super().__init__()

        # Setup anything else you want
        self.chromosome_length = 20
        self.parent_selection_impl = Parent_Selection.Rank.stochastic_arithmetic

    # Define methods like so:
    def gene_impl(self):
        """Default random gene = integer from 1 to 10."""
        return random.randint(1, 10)

    def survivor_selection_impl(self):
        """Adds the best half of the population to the next population."""
        self.population.append_children(self.population[:len(self.population)//2])


ga = My_GA()
```

## Set Attributes During Initialization

If for whatever reason you need to define GA objects with specific attributes *during initialization*, then you may do so using `kwargs`.

```python
from EasyGA import *

ga = GA(
    chromosome_length = 20,
    gene_impl = lambda: random.randint(1, 10),
    parent_selection_impl = Parent_Selection.Rank.stochastic_arithmetic,
)
```
