Here you can find all the different methods to graph the progress of your genetic algorithm.

### Functions to graph
Explain what this section is all about


#### Graphing all generations total fitness:

<img height="300px" align="left" src="https://github.com/danielwilczak101/EasyGA/blob/media/images/total_fitness_generation.png" />

<br />
<br />

```Python
ga.graph.generation_total_fitness()
```

Graphing each generations total fitness. The [standard EasyGA](https://github.com/danielwilczak101/EasyGA/wiki/Getting-Started-Guide#easyga-example) was used with 100 generations and a population size of 50.

#### Example of how total fitness is calculated
```bash
Current population:
Chromosome - 0 [5][5][5][5][5][5][5][5][5][5] / Fitness = 10
Chromosome - 1 [5][5][5][5][5][5][5][5][5][5] / Fitness = 10
Chromosome - 2 [5][5][5][5][5][5][5][5][5][5] / Fitness = 10
Chromosome - 3 [5][5][5][5][5][5][9][5][5][5] / Fitness = 9
```

Current generation total fitness would be 39.
<br />

#### Graphing highest value chromosome:

<img height="300px" align="left" src="https://github.com/danielwilczak101/EasyGA/blob/media/images/highest_value_chromosome.png" />

<br />
<br />

```Python
ga.graph.highest_value_chromosome() 
```

Highest value chromosome is used to show the highest value chromosome of each generation. The [standard EasyGA](https://github.com/danielwilczak101/EasyGA/wiki/Getting-Started-Guide#easyga-example) was used with 100 generations and a population size of 50.
<br />
<br />
<br />
<br />
<br />
<br />

#### Graphing lowest value chromosome:

<img height="300px" align="left" src="https://github.com/danielwilczak101/EasyGA/blob/media/images/lowest_chromosome_value.png" />

<br />
<br />

```Python
ga.graph.lowest_value_chromosome() 
```

Lowest value chromosome is used to show the lowest value chromosome of each generation. This can be useful when trying to reduce some type of error in your fitness function. The example graph uses the [minimize fitness sum](https://github.com/danielwilczak101/EasyGA/wiki/Fitness-Function-Examples#minimize-the-fitness-sum) example.
<br />
<br />
<br />
<br />
<br />

### Change style and size
How each function has its ability to graph with different styles and sizes

```Python
ga.lowest_value_chromosome("bar",[6,6]) 
```

**Style of graph:**
```bash
"bar"
"line"
"scatter"
```