Here you can find all the different methods to graph the progress of your genetic algorithm.

### Functions to graph
Explain what this section is all about

```Python
ga.graph.generation_total_fitness()
```


#### Graphing lowest value chromosome:

<img height="300px" align="left" src="https://github.com/danielwilczak101/EasyGA/blob/media/images/lowest_chromosome_value.png" />

<br />
<br />

```Python
ga.graph.highest_value_chromosome() 
```

Lowest value chromosome is used to show the lowest value chromosome of each generation. This can be useful when trying to reduce some type of error in your fitness function. The example graph uses the [minimize fitness sum](https://github.com/danielwilczak101/EasyGA/wiki/Fitness-Function-Examples#minimize-the-fitness-sum) example.
<br />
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