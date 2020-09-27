## Downloading Python

* EasyGA runs on Python 3.0+
* If you don't already have Python installed, you can install it here: https://www.python.org/downloads/

## Pip Installing

* EasyGA can be easily installed using pip
* Pip comes pre-installed with all Python versions after 2.7
* But, if you don't already have pip installed, you can follow these instructions to install: https://pip.pypa.io/en/stable/installing/

* Once pip is installed, you can run the following line in the terminal to install EasyGA:

```bash 
pip install EasyGA
```

## Importing EasyGA

* Importing EasyGA into your .py file is as easy as adding the following line of code to the top of the file:

```Python
import EasyGA
```

## HelloWorld Example

```Python
import EasyGA

# Create the Genetic algorithm
ga = EasyGA.GA()

# Evolve the default genetic algorithm
ga.evolve()

# Print out the finished population
ga.population.print_all()
```

### Output
```bash
Put output here
```