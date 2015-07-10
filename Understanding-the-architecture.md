![](https://raw.githubusercontent.com/shankarj/PyPlan/master/resources/pyplan.png)
The library is built in an object-oriented fashion to enable developers to easily use and extend. There are two main abstract-base classes in the library; Agent and Simulator. The other main class is the Dealer which executes the desired number of simulations and returns various statistics about each game that was played. The parameters for initiating a dealer class are the list of agents, simulator object, number of simulations, horizon value for each simulation and the output file to which the results are written.

```
# DEALER CLASS CONSTRUCTOR
def __init__(self, agents_list, simulator, num_simulations):
```

The agent and simulator base classes are inherited to create new planning agents and domains respectively. The agent class takes a copy of the simulator and rollout policy during its instantiation. Every agent uses this copy of the simulator to run the rollouts. This simulator could be the copy of the actual simulator used in the game or a partial version of the simulator. All the other parameters for agent instantiation depends on the agent's characteristics. 

```
# CONSTRUCTOR OF INCREMENTAL UNIFORM AGENT AS AN EXAMPLE.
def __init__(self, simulator, rollout_policy, pull_count=5, horizon=5, heuristic=0):
    self.agentname = self.myname
    self.rollout_policy = rollout_policy
    self.heuristicvalue = heuristic
    self.pull_count = pull_count
    self.simulator = simulator.create_copy()
    self.horizon = horizon
```

The simulator class stores the current state of the game and its status. The current state object holds the information about the state of the game and the player's turn. The dealer runs all the simulations. It stores the list of agents and a copy of the simulator. The dealer class executes the gameplay by calling each agent during its turn. It aggregates the statistics of each move by the agents and returns it back to the invoking function.

```
# CONSTRUCTOR OF CONNECT4 SIMULATOR AS AN EXAMPLE
def __init__(self, num_players, boardwidth=7, boardheight=6):
    self.current_state = connect4state.Connect4StateClass(num_players)
    self.numplayers = num_players
    self.winningplayer = None
    self.gameover = False
    self.board_height = 6
    self.board_width = 7
```

The statistics of each move include the action taken by the agent and the reward obtained. The dealer also calculates the time taken for every move. Using this, we could calculate the overall statistics for the given number of simulations.