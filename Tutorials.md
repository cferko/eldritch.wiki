# Knowledge Partitioning

The mechanic of in-game races allows us to spread prerequisite knowledge among multiple students within a group, so that they will need to collaborate in order to solve more complex tasks. 

## The Basic Tutorial

Prior to the "live" component of Eldritch, each student is assigned to a character with a given house and race. The students then complete a short tutorial which introduces them to the Jupyter environment and equips them with the programming background necessary to work on their campaign tasks. All students complete a "basic" segment of the tutorial, which introduces general computer science concepts which are required for most in-game tasks. The learning goals for the basic tutorial include:

1. Familiarity with the Jupyter environment.
     * Understand how to run code within a cell.
     * Realize that code in cells can be modified and re-run, leading to different output.
     * Know how to insert additional cells, if one desires more space for analysis.
     * Know how to use the `%checkpoint` magic, which is used to save progress in-game.
2. Knowledge of basic data types and operations.
     * Be able to use the `print` statement in Python to display text.
     * Understand how to perform basic arithmetic operations on numeric data types, such as adding integers.
     * Know how to assign values to variables using the `=` operator.
     * Recognize basic manipulations on string data types, such as concatenation using `+`.
     * Recognize the boolean values `True` and `False` as distinct data types.
3. Understanding of lists and iteration.
     * Recognize that the list data type `[]` contains a collection of other variables.
     * Be able to write a `for` loop which iterates through the contents of a list.
     * Understand how to access elements of 2D arrays, by analogy with lists of lists.
4. Familiarity with flow control and logic.
     * Be able to handle multiple cases using `if`, `elif`, and `else`.
5. Knowledge of functions.
     * Be able to evaluate a function on arbitrary input.
     * Know how to create a new function using `def`. 

## The Extended Tutorials

In addition, students complete an additional tutorial component in addition to the "basic" segment above, which is determined by the character's in-game race. These confer more specialized knowledge which will be needed for sophisticated tasks in the "live" segment of the game.

For example, students with the Forgeling race will complete a short tutorial component focusing on random number generation using the [numpy.random](http://docs.scipy.org/doc/numpy/reference/routines.random.html) library. This will equip them for the campaigns which require simulation or sampling; for example, House Donric's main campaign involves simulating the results of battles, which requires random number generation to handle uncertainty. The learning goals for the Forgeling extended tutorial include

1. Generation of random samples.
     * Be able to sample a random integer between upper and lower bound values.
     * Understand how to generate a random sample from a standard normal distribution.
     * Know how to draw a random choice from a given list or iterable data structure.

2. Basic statistical analysis of simulations.
     * Understand how to repeat a random calculation many times using a `for` loop.
     * Know how to examine simple statistical results of ensembles of simulations, such as averages.

Students with the Kalashi race will complete an extended tutorial which introduces them to some plotting and visualization tools using [matplotlib](http://matplotlib.org). These skills will allow the Kalashi character(s) in a given group to help other students quickly view and understand numerical data. The learning goals for the Kalashi tutorial include

1. Generation of plots.
     * Know how to create a line plot from a list of numerical data.
     * Understand how to generate a histogram from a list of observations.
     * (Optional) Recognize the ideas behind representing 2D data using a heatmap or surface plot.

2. Formatting data for plotting.
     * Given a description of data, be able to generate the corresponding lists to pass into the plotting API.

Students with the human race play characters that bear one of the eldritch marks, which give them a special advantage in a particular type of magic. This section remains TODO: what should the extended tutorial for a human character be? Perhaps there can be a separate one for each of the twelve houses, which emphasizes the abilities conferred by that house's mark (and thus focuses on the specific skills required for the corresponding main quest).