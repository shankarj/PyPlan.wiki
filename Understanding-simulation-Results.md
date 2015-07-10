Obtaining the results
=====================

The start_simulation() function of the dealer class executes the given simulations and internally stores the statistics of each run. The simulation_stats() function returns an array including the statistics and the winning agent of each simulation. We could obtain this information and process it as needed.

```
dealer_object.start_simulation()
[results, winner_list] = dealer_object.simulation_stats()
```

Understanding the results object
================================

The results object is a multidimensional array returned from the simulation_stats() function. It stores the reward and the action taken during each move of a game/simulation for all the games/simulations given in the configuration.

The structure of this object is given below to get a better understanding:

```
results
|------- SIMULATION 0
|            |-------- MOVE 0 - [reward vector, action object]
|            |-------- MOVE 1 - [reward vector, action object]
|            |-------- MOVE 2 - [reward vector, action object]
|            |-------- MOVE 3 - [reward vector, action object]
|
|------- SIMULATION 1
|            |-------- MOVE 0 - [reward vector, action object]
|            |-------- MOVE 1 - [reward vector, action object]
|            |-------- MOVE 2 - [reward vector, action object]
|            |-------- MOVE 3 - [reward vector, action object]
```

As an example, if we need to get the reward of agent one after first move of second simulation then we will get it as follows:

```
results[1][0][0][0] # ZERO BASED INDEX
```

**General format : result[w][x][y][z]**

w - Simulation number  
x - Move number  
y - 0 or 1. 0 - Reward vector. 1 - Action object taken in this move.  
z - Player count.  

To get the total reward of first simulation for agent one, we could write a loop as below:

```
agent_one_total_reward = 0.0

for move in results[0]:
    agent_one_total_reward += move[0][0] 
    # move[0] points to the reward vector. move[0][0] points to agent one's reward after taking the move.

```

**Note:** Certain games/domains include summing up all the rewards obtained after each move (ex. Tetris). Other domains might include a reward value at the end/final state (ex. Tic-tac-toe). It purely depends on how we model a domain. For better analysis, the reward and action object of each move is given. For details on how these numbers are crunched and displayed by default, refer to [[Understanding main.py|Understanding main.py]]. You could also customize your own way of processing and displaying the results by modifying main.py or a custom file ([Custom simulations](https://github.com/shankarj/PyPlan/wiki/Running-simulations#writing-custom-simulations))