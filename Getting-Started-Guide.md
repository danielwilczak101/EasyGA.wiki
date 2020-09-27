# Downloading Python

* EasyGA runs on Python 3.0+
* If you don't already have Python installed, you can install it here: https://www.python.org/downloads/

# Pip Installing

* EasyGA can be easily installed using pip
* Pip comes pre-installed with all Python versions after 2.7
* But, if you don't already have pip installed, you can follow these instructions to install: https://pip.pypa.io/en/stable/installing/

* Once pip is installed, you can run the following line in the terminal to install EasyGA:

> $ pip install EasyGA

# Importing EasyGA

* Importing EasyGA into your .py file is as easy as adding the following line of code to the top of the file:

> `import EasyGA`

# Initialization

* Once EasyGA has been imported into your project, it's just a few lines of code to initialize your 'ga'
* First, you must create your 'ga' object with something like:

> `ga = EasyGA.GA()`
* Next, you must create a 'population', 'chromosome', and 'gene' for your ga

> `population = ga.make_population()`

> `chromosome = ga.make_chromosome()`

> `first_gene = ga.make_gene(10)`

> `second_gene = ga.make_gene(20)`

* Next, you must add the genes to the chromosome and the chromosome to the population

> `chromosome.add_gene(first_gene)`

> `chromosome.add_gene(second_gene)`

> `population.add_chromosome(chromosome)`

* That's it, your 'ga' is now set-up to be manipulated. You can print out your results to confirm it worked:

> `print(first_gene)`

> `print(second_gene)`

> `print(population)`

> `population.print_all()`

* The results should look like this:

[10]

[20]

[10][20]

Current population:

Chromosome - 0 [10][20] / Fitness = None