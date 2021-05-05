Here you can find all the different methods to graph the progress of your genetic algorithm. 

  * [Graphing functions](https://github.com/danielwilczak101/EasyGA/wiki/Graph-Data#graphing-functions)
    * [All generations total fitness](https://github.com/danielwilczak101/EasyGA/wiki/Graph-Data#graphing-all-generations-total-fitness)
    * [Highest value chromosome](https://github.com/danielwilczak101/EasyGA/wiki/Graph-Data#graphing-highest-value-chromosome)
    * [Lowest value chromosome](https://github.com/danielwilczak101/EasyGA/wiki/Graph-Data#graphing-lowest-value-chromosome)
    * [All of the runs in the database](https://github.com/danielwilczak101/EasyGA/wiki/Graph-Data#graphing-all-of-the-runs-in-the-database)
    * [Average of all of the runs in the database](https://github.com/danielwilczak101/EasyGA/wiki/Graph-Data#average-of-all-of-the-runs-in-the-database)
  * [Show multiple plots at same time](https://github.com/danielwilczak101/EasyGA/wiki/Graph-Data#show-multiple-plots-at-same-time)
  * [See past runs](https://github.com/danielwilczak101/EasyGA/wiki/Graph-Data#want-to-see-past-runs)
  * [Change the graph](https://github.com/danielwilczak101/EasyGA/wiki/Graph-Data#change-the-graph)
  * [Using matplotlib and EasyGA graphing](https://github.com/danielwilczak101/EasyGA/wiki/Graph-Data#create-your-own-using-matplotlib-and-easyga-graphing)

### Graphing functions
Graphing is based on the **matplotlib** framework. The graph data is pulled using prebuilt database functions that can be found on the [Store / Access page](https://github.com/danielwilczak101/EasyGA/wiki/Store---Access-Data).


#### Graphing all generations total fitness:

<img height="310px" align="left" src="https://raw.githubusercontent.com/danielwilczak101/EasyGA/media/images/total_fitness_generation.png" />

```Python
import EasyGA

ga = EasyGA.GA()
ga.evolve()

ga.graph.generation_total_fitness()
ga.graph.show()
```

Graphing each generations total fitness. The [standard EasyGA](https://github.com/danielwilczak101/EasyGA/wiki/Getting-Started-Guide#easyga-example) fitness function was used with 100 generations and a population size of 50.

#### Example of how total fitness is calculated
```bash
Current population:
Chromosome - 0 [5][5][5][5][5][5][5][5][5][5] / Fitness = 10
Chromosome - 1 [5][3][5][4][8][9][8][5][5][5] / Fitness = 5

# Current generation total fitness would be 15.
```

#### Graphing highest value chromosome:

<img height="310px" align="left" src="https://github.com/danielwilczak101/EasyGA/blob/media/images/highest_value_chromosome.png" />

<br />
<br />

```Python
import EasyGA

ga = EasyGA.GA()
ga.evolve()

ga.graph.highest_value_chromosome() 
ga.graph.show()
```

Highest value chromosome is used to show the highest value chromosome of each generation. The [standard EasyGA](https://github.com/danielwilczak101/EasyGA/wiki/Getting-Started-Guide#easyga-example) fitness function was used with 100 generations and a population size of 50.
<br />
<br />


#### Graphing lowest value chromosome:

<img height="310px" align="left" src="https://github.com/danielwilczak101/EasyGA/blob/media/images/lowest_chromosome_value.png" />

<br />
<br />
<br />

```Python
import EasyGA

ga = EasyGA.GA()
ga.evolve()

ga.graph.lowest_value_chromosome() 
ga.graph.show()
```

Lowest value chromosome is used to show the lowest value chromosome of each generation. This can be useful when trying to reduce some type of error in your fitness function. The example uses [minimize fitness](https://github.com/danielwilczak101/EasyGA/wiki/Minimize-Fitness) example.
<br />
<br />

#### Graphing all of the runs in the database:

<img height="310px" align="left" src="https://raw.githubusercontent.com/danielwilczak101/EasyGA/media/images/graph_all_config_id.png" />

<br />
<br />
<br />

```Python
import EasyGA

for _ in range(5):
    ga = EasyGA.GA()
    ga.evolve()

ga.graph.generation_total_fitness("all")
ga.graph.show()
```

<br />
<br />

Each of the functions above have the ability to use the "all" parameter to graph each of the runs("Config_id") has in the database. Using different colors to show the lines apart.

#### Average of all of the runs in the database

<img height="310px" align="left" src="https://github.com/danielwilczak101/EasyGA/blob/media/images/Average_all.png" />

<br />
<br />
<br />

```Python
import EasyGA

for _ in range(5):
    ga = EasyGA.GA()
    ga.evolve()

ga.graph.generation_total_fitness("average")
ga.graph.show()
```

<br />
<br />

Sometimes showing all the run lines on one graph can get messy so showing an average of all of them can have great incite to your data.

#### Show multiple plots at same time:

<img height="350px" align="left" src="https://github.com/danielwilczak101/EasyGA/blob/media/images/both_average_all.png" />

To graph more than one graph at a time you can use matplotlib's sub plot feature with our graphing functions.

```Python
import matplotlib.pyplot as plt

import EasyGA

for _ in range(2):
    # Create a new genetic algorithm each loop.
    ga = EasyGA.GA()
    ga.evolve()
    ga.print_population()

# Graph the average of the two runs.
plt.subplot(1, 2, 1)
ga.graph.highest_value_chromosome("average")

# Graph all the runs.
plt.subplot(1, 2, 1)
ga.graph.highest_value_chromosome("all")

# Show the graph.
ga.graph.show()
```

To quote [w3school documentation](https://www.w3schools.com/python/matplotlib_subplots.asp) because they explain it really well.

```Python
plt.subplot(1, 2, 1)
#the figure has 1 row, 2 columns, and this plot is the first plot.

plt.subplot(1, 2, 2)
#the figure has 1 row, 2 columns, and this plot is the second plot. 
```

### Want to see past runs?
Check out the [ga.past_runs()](https://github.com/danielwilczak101/EasyGA/wiki/Config-Table#past-runs) function on the config page to see a summery of your past ga runs. 

## Change the Graph

### Types of standard plots
Choosing a plot can be done in two different ways. The difference between them is accessibility to the full range of Matplotlib. We've found that really only a few graphs are normally used so we made it easier for you to use. 

```Python
ga.graph.type_of_plot = "bar"
ga.graph.type_of_plot = "line"
ga.graph.type_of_plot = "scatter"
```

EasyGa allows to also change the yscale.By default it is set to "linear". To see all the available scales please see the [matplotlib yscale documentation](https://matplotlib.org/3.3.3/api/_as_gen/matplotlib.pyplot.yscale.html). 
```Python
ga.graph.yscale = "linear"
ga.graph.yscale = "log"
ga.graph.yscale = "symlog"
etc
```

## Create your own using matplotlib and EasyGA graphing

Option two allows you to change the graph to whatever type is supported by Matplotlib. Please see their [documentation](https://matplotlib.org/3.3.2/tutorials/introductory/sample_plots.html) for more information. It is worth noting that the ga.graph function must be after the graph has been created using plt.figure.

### Full Example

```Python
import EasyGA
import matplotlib.pyplot as plt

# Create the genetic algorithm
ga = EasyGA.GA()

# Create 50 chromosomes each with 10 genes and 150 generations
ga.population_size = 100
ga.chromosome_length = 10
ga.generation_goal = 150

# Evolve the genetic algorithm
ga.evolve()

# Plot the data from the genetic algorithm
plt.figure(figsize = [6, 6])
ga.graph.highest_value_chromosome()  # Change this so it doesn't make its own figure or show
plt.xlabel('My datas generations')             # override the xlabel
plt.ylabel('How well the fitness is')  # override the ylabel
plt.title('My GA fitness x generations')     # override the title
plt.show()

```

#### Output
<img src="https://github.com/danielwilczak101/EasyGA/blob/media/images/plt_example.png" />
