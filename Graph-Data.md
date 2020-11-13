Here you can find all the different methods to graph the progress of your genetic algorithm. To change what the graph looks like. Please see the [Change the Graph](https://github.com/danielwilczak101/EasyGA/wiki/Graph-Data#change-the-Graph) section. 

### Functions to graph
Graphing is based on the **matplotlib** framework. The graph data is pulled using prebuilt database functions that can be found on the [Store / Access page](https://github.com/danielwilczak101/EasyGA/wiki/Store---Access-Data).


#### Graphing all generations total fitness:

<img height="300px" align="left" src="https://github.com/danielwilczak101/EasyGA/blob/media/images/total_fitness_generation.png" />

```Python
ga.graph.generation_total_fitness()
```

Graphing each generations total fitness. The [standard EasyGA](https://github.com/danielwilczak101/EasyGA/wiki/Getting-Started-Guide#easyga-example) was used with 100 generations and a population size of 50.

#### Example of how total fitness is calculated
```bash
Current population:
Chromosome - 0 [5][5][5][5][5][5][5][5][5][5] / Fitness = 10
Chromosome - 1 [5][3][5][4][8][9][8][5][5][5] / Fitness = 5
```

Current generation total fitness would be 15.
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

## Change the Graph

### Types of standard plots
Choosing a plot can be done in two different ways. The difference between them is accessibility to the full range of Matplotlib. We've found that really only a few graphs are normally used so we made it easier for you to use. 
#### Option 1
```Python
ga.graph.type_of_plot = "bar"
ga.graph.type_of_plot = "line"
ga.graph.type_of_plot = "scatter"
```


## Create your own using matplotlib and EasyGA graphing

Option two allows you to change the graph to whatever type is supported by Matplotlib. Please see their [documentation](https://matplotlib.org/3.3.2/tutorials/introductory/sample_plots.html) for more information
```Python
ga.graph.type_of_plot = EasyGA.plt.scatter
```

### Labels
STILL NEEDS TO WORK IN THE CODE
```Python
ga.graph.xlabel = None
ga.graph.ylabel = None
ga.graph.title = None
```

### Scales
There many y scales that are support my Matplotlib. Four common ones are "linear", "log", "symlog", "logit". To find more information on this please see the Matplotlib [documentation](https://matplotlib.org/3.1.1/api/_as_gen/matplotlib.pyplot.yscale.html).
```Python
ga.graph.yscale = "log"
```

### Sizes
Standard sizes are in inches to be displayed. You can always expand the window once the code has complied.
```Python
ga.graph.size = [6,6]
```
