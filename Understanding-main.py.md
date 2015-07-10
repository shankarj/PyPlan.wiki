The main.py file includes two functions:

1. call_dealer()
2. results_calculation()

The call_dealer() function
--------------------------

This function sets up the stage for simulation by passing the created agent objects and simulator object to the dealer along with the simulation configurations.

1. The first part of this function is to understand the command line arguments and set the necessary variables.  
2. The second part is to check whether we need to run the jobs file or mysimulation.py.  
3. If we need to run the jobs xml file, jobparser.py is called, XML file is parsed and this file returns the agent and simulator objects
4.  To execute mysimulation.py, we call mysimulation.create_simulation() which returns an array that includes the agents and simulator (refer [Using mysimulation.py](https://github.com/shankarj/PyPlan/wiki/Quick-Start#using-mysimulationpy))

The results_calculation() function
----------------------------------

To understand the returned results object, please refer [Understanding Simulation results](https://github.com/shankarj/PyPlan/wiki/Understanding-simulation-Results)

This function takes the results and winner_list objects and few other parameters as given below:

```
def results_calculation(results, winner_list, players_count, output_file, simulation_count):
   ...
```

The first part of this function sums up the reward of every move for each agent/player in the list for every game/simulation. This is followed by calculating the average of all these total reward in a simulation for each agent/player. The average wins for each agent/player is also calculated. The results are printed on the terminal by enabling the verbose option (using the -v option while running main.py). It is also written to the specified output file.

**Note:** To know the time per move, enable verbose option using -v while running the main.py. The time per move is calculated in the dealer.