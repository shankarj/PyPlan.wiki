Adding new domains to PyPlan requires relatively more work than adding new agents. The simulator of a every domain needs two classes to be defined along with it; a state class and an action class. 

Please find the structure of the Simulator base class in the PyPlan architecture below.

![PyPlan Architecture](https://raw.githubusercontent.com/shankarj/PyPlan/master/resources/pyplan.png)

Every State class must hold a private dictionary current_state with two values state_val and current_player. Python is a dynamically typed language. Hence the state_val could be dynamically assigned to different types of state values for the same domain as needed.

current_player is the turn of the agent that needs to take the action on the current_state. Python assigns objects to the other by reference. So we need to define a create_copy method for all the custom objects created in PyPlan; simulator, state, action and agents. This method creates new copies of all the private variables and returns
a new object. 

The get_valid_actions() method of the simulator returns all the possible actions from the current state of the simulator. The take_action() method returns the reward of taking the given input action object on the current
state of the simulator.

An example simulator skeleton is given below(newsimulator.py):

```
from abstract import abssimulator
from actions import newsimulatoraction #DEFINE THIS ACTION
from states import newsimulatorstate #DEFINE THIS STATE

class NewSimulatorClass(abssimulator.AbstractSimulator):
    def __init__(self):
        # INITIALIZE NUMBER OF PLAYERS, INITIAL STATE AND OTHER SIMULATOR RELATED DETAILS HERE.
        self.current_state = newsimulatorstate.NewSimulatorStateClass()
        pass

    def create_copy(self):
        # This function returns a copy of your simulator. Usual Python copy passes only the reference.
        # For more information regarding how to do this, open Connect4Simulator.py and check this function.
        pass

    def reset_simulator(self):
        # Reset the simulator values.
        pass

    def get_simulator_state(self):
        # Return current state
        return self.current_state

    def change_turn(self):
        # Change the current turn to the next player according to domain rules.
        pass

    def take_action(self, action):
        # Given an action class, take the action on current_state and update the current_state
        pass

    def get_valid_actions(self):
        # Get valid actions that could be taken on current_state.
        pass

    def is_terminal(self):
        # return a bool stating if current_state is terminal.
        pass
```

The abstract base structure of the state and action classes are given below:

**Action Class**

```
from abstract import absaction

class NewSimulatorActionClass(absaction.AbstractAction):

	def __init__(self, action):
		# Initialize the necessary action values
		self.actionposition = action['position']
		self.action = action['value']

	def get_action(self):
		# Return current action values
		temp = {}
		temp['position'] = self.actionposition
		temp['value'] = self.action
		return temp

```

**State Class**

```
from abstract import absstate

class NewSimulatorStateClass(absstate.AbstractState):
    def __init__(self, num_players):
        # Initialize the state values.
        self.current_state = {
            "state_val": [0] * num_players,
            "current_player": 1
        }

    def set_current_state(self, state):
        # Changes the current state to a new state value
        self.current_state = state

    def get_current_state(self):
        # Returns the current state
        return self.current_state

    def create_copy(self):
        # Custom deep copy of the current state values and returns a new copy of the self object.
        pass
```