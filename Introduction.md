This is an introduction to how the built-in methods work. Built-In methods allow you to change the way EasyGA functions. In this section, we will talk about the different parts of a genetic algorithm and how EasyGA handles those parts.

### EasyGA Design
The EasyGA algorithm can be split up into the few key steps that define functionality. Each of these steps have built-in methods to handle them or you can add your own for added functionality:
* [Initialization](https://github.com/danielwilczak101/EasyGA/wiki/Initialization)
* [Parent Selection](https://github.com/danielwilczak101/EasyGA/wiki/Parent-Selection)
* [Crossover](https://github.com/danielwilczak101/EasyGA/wiki/Crossover)
* [Mutation](https://github.com/danielwilczak101/EasyGA/wiki/Mutation)
* [Survivor Selection](https://github.com/danielwilczak101/EasyGA/wiki/Survivor-Selection)
* [Termination Point](https://github.com/danielwilczak101/EasyGA/wiki/Termination-Point)

Each of these steps interacts with each other in a cycle that evolves the genetic algorithm, similar to the diagram below. The genetic algorithm is first initialized and then evolved until it reaches its termination point.

<img src="https://github.com/danielwilczak101/EasyGA/blob/media/images/finalIntroDiagram%20(1).png">

## Initialization
Initialization is the process responsible for generating a new population based on attributes that can be specified in code.

EasyGA has only one built-in method for handling this process, which is ```random_initialization```. This method will return a new population filled with random values. _You can learn more about it by clicking [here](https://github.com/danielwilczak101/EasyGA/wiki/Initialization)_
## Parent Selection
Parent Selection is the process responsible for choosing chromosomes to add to the ```mating_pool```, which will be used to create the next generation.

EasyGA has three built-in methods for handling this process; these being ```tournament```, ```roulette```, and ```stochastic```. _You can learn more about each of these by clicking [here](https://github.com/danielwilczak101/EasyGA/wiki/Parent-Selection)_
## Crossover
Crossover is the process responsible for creating new chromosomes based on the ```mating_pool``` and adding them to the population. It is split into two classes, these being ```Individual``` and ```Population```

EasyGA has two built-in methods for the Population class: ```sequential_selection``` and ```random_selection```.

Within the Individual class, there are three built-in methods: ```single_point```, ```multi_point```, and ```uniform```. Additionally, within the ```Individual``` class, there is another class specific to numerical genes called ```Arithmetic```. This class contains its own four methods called: ```int_random```, ```int_weighted```, ```float_random```, ```float_weighted```. _You can learn more about each of these by clicking [here](https://github.com/danielwilczak101/EasyGA/wiki/Crossover)_.
## Mutation
Mutation is the process responsible for generating a new chromosome that has had its genes altered. Similar to crossover, it is split into two class: ```Individual``` and ```Population```

Within the Population class, there is just one built-in method: ```random_selection```.

Within the Individual class, there are two built-in methods: ```whole_chromosome``` and ```single_gene```. _You can learn more about each of these by clicking [here](https://github.com/danielwilczak101/EasyGA/wiki/Mutation)_.
## Survivor Selection
Survivor Selection is the process responsible for filling the next generation with enough chromosomes after the children are added.

EasyGA has three built-in methods to handle this process, these being ```fill_in_best```, ```fill_in_random```, ```fill_in_parents_then_random```.  _You can learn more about each of these by clicking [here](https://github.com/danielwilczak101/EasyGA/wiki/Survivor-Selection)_.
## Termination Point
Termination is the process responsible for terminating the genetic algorithm from running.

EasyGA has only one built-in method to handle this process: ```fitness_and_generation_based```. _You can learn more about each of these by clicking [here](https://github.com/danielwilczak101/EasyGA/wiki/Termination-Point)_.
