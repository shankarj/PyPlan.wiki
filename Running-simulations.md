There are three ways of running simulations using PyPlan:

1. Using a XML jobs file.  
2. Using mysimulation.py.  
3. Write custom simulations and obtaining the results.  

Using a XML Jobs file
----------------------

PyPlan includes a XML Job Parser using which sets of simulations could be run. This is useful to run large number of simulations with varying agents and simulators sequentially.

The code below shows a number of simulations between different agent configurations. The jobs file is specified using the -j option while running as given below.

```
python main.py -j jobs.xml -v
```

The structure of this file starts with a root node jobs tag. Every job is dened in a job node. The parameters of each job node are the same as that of its dealer object instantiation. Every agent is dened in a player node inside a job tag. The parameters of each player are same as its object's parameters during instantiation. The results of each job is printed on the console by default and to the file given in the parameter output_file. The number of simulations is given using the parameter sim_count and the domain type using the game parameter. An example of this file is given below.

```
<jobs>
   <job playercount ="2" sim_count ="500" sim_horizon="100" game="yahtzee" output_file="Results/locm_yahtzee_256_g500.csv ">
        <player number ="5" num_simulations ="1024" uct_constant ="30" horizon ="100" time_limit=" -1"/ >
        <player number ="8" num_simulations="8" threadcount="32" uct_constant="30" horizon="100" time_limit ="-1"/>
   </job>

   <job playercount="2" sim_count="500" sim_horizon="100" game="yahtzee" output_file="Results/locm_yahtzee_1024_g500.csv">
         <player number="5" num_simulations ="1024" uct_constant ="30" horizon ="100" time_limit="-1"/ >
         <player number="8" num_simulations="32" threadcount="32" uct_constant ="30" horizon="100" time_limit="-1"/>
   </job>
</jobs>
```

**Note:**

1. If the time_limit is specified then the num_simulations is not considered. If the num_simulations has to be considered then set time_limit=-1  
2. The player number is given in the [Modules Available](https://github.com/shankarj/PyPlan#modules-available) section.

Using mysimulation.py
----------------------

Please refer [[Quick Start|Quick Start]]

Writing custom simulations
--------------------------

Import all the three main Python files.

```
import dealer
from agents import *
from simulators import *
```

The DealerClass initiates a simulation between a given number of agents for the chosen simulator. The constructor is given below.

```
def __init__(self, agents_list, simulator, num_simulations):
```

Input the list of agent objects, simulator object, and the number of simulations(int). A sample usage is given as follows :

Create the simulator object

```
simulator_obj = tictactoesimulator.TicTacToeSimulatorClass(starting_player = 1, num_players = 2)
```

Create agents

```
agent_one = randomagent.RandomAgentClass(simulator = simulator_obj)
agent_two = uniformagent.UniformRolloutAgentClass(simulator = simulator_obj, rollout_policy = agent_one, pull_count = 3)
agent_three = uniformagent.UniformRolloutAgentClass(simulator = simulator_obj, rollout_policy = agent_two, pull_count = 3)

agents_list = [agent_three, agent_one]
```

You can see that the first agent (agent_three) is a nested uniform rollout agent. The second agent (agent_one) is a simple random agent.

Create dealer object and start simulation

```
dealer_object = dealer.DealerClass(agents_list, simulator_obj, num_simulations = 1)
dealer_object.start_simulation()
```

To understand how the dealer_object returns the result, please refer to [[Understanding simulation Results|Understanding simulation Results]]

Command line options
====================

-j - Using a jobs file. Usage : python main.py -j [jobs file name]  
-v - Verbose. Outputs the results on the terminal. Usage : python main.py -v  