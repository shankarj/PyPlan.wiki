The structure of the abstract base agent class is shown in the architecture. Every agent must specify definition for the methods select_action(), get_agent_name() and create_copy(). 

The simulator calls the method select_action() on a agent to get the action to be taken on the simulator by passing the current state to the agent. The instantiation parameters for every agent depends on its characteristics except a copy of simulator.

A sample abstract agent class is as given below(newagent.py):

```
from abstract import absagent

class NewAgentClass(absagent.AbstractAgent):

def __init__(self, simulator):
        # Initialize the agent values here. Ex: rollout policy, horizon, heuristic value
        self.simulator = simulator.create_copy()

def create_copy(self):
        # Custom deep copy method for agents. Return a new copied object of self class.
        pass

def select_action(self, current_state):
        # The simulator calls this method of the agent during its turn.
        # Given the current state of the domain, return the best action from your agent.
        pass
```