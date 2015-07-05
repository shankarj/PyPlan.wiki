There are three ways of running simulations using PyPlan:

1. Using a XML jobs file.  
2. Using mysimulation.py.  
3. Write custom simulations and obtaining the results.  

The second way of using mysimulation.py is the easiest way to get your simulations running. The details of using this are given below. Please navigate to [[Running simulations|Running simulations]] page to know more about the other methods.

Using mysimulation.py
---------------------

Open mysimulation.py file and change the variables given below (declared in global scope). All these variables must have a value set before running the simulations.

```
game_name = "-YOUR-SIMULATOR-NAME-"
output_file_name = "-OUTPUT-FILE-NAME-"
players_count = 2 #AGENTS COUNT
simulation_count = 5 #NUMBER OF SIMULATIONS TO RUN
simulation_horizon = 20 #HORIZON FOR EACH SIMULATION.
```

You could see the function create_simulation() declared in the file mysimulation.py. This function should be edited to create the necessary agents and the simulator object. This function returns an array of two values containining the simulator object and the list of agents as given below:

```
return [simulator_obj, agents_list]
```

Here is a sample code for create_simulation() function that creates two agents (random and UCT) and a Connect4 simulator.

```
def create_simulation():
    simulator_obj = connect4simulator.Connect4SimulatorClass(num_players = players_count)
    agent_random = randomagent.RandomAgentClass(simulator=simulator_obj)
    agent_uct = uctagent.UCTAgentClass(simulator=simulator_obj, rollout_policy=agent_random, tree_policy="UCB",
                                        num_simulations=100,
                                        uct_constant=0.8,
                                        horizon=100,
                                        time_limit=-1)

    agents_list.append(agent_random)
    agents_list.append(agent_uct)

    return [simulator_obj, agents_list]
```

To run your custom simulation, navigate to the main PyPlan directory and run it via Python as given below:

Navigate to the PyPlan directory in your local machine using command prompt / terminal. Execute main.py as given below

```
python main.py -v
```

Refer to [Command line options](https://github.com/shankarj/PyPlan/wiki/Running-simulations#command-line-options) section to know more about the command line options available in PyPlan.