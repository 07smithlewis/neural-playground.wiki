# List of projects and descriptions:

## NEAT.py

An attempt at directly implementing the NEAT (Neuroevolution of Augmenting Topologies) algorithm laid out in a paper by Kenneth O. Stanley and Risto Miikkulainen 

http://nn.cs.utexas.edu/downloads/papers/stanley.cec02.pdf

## Skirmish.py

An agent based machine learning team fighting simulation, implementing NEAT.py

### Setup

A number of agents are created in a 2D virtual space. Each agent is given an empty (No connections or hidden nodes) neural network to control its actions.

**Network Inputs**: Vision (The area in front of the agent is split into sections based on angle, the inputs are equal to the number of agents within those sections. The agent is given separate vision for agents on its team, and agents on other teams.), agent health, agent energy (A resource the agent may use to move / attack)

<p align="center"> 
<img src="https://i.imgur.com/wsHXOYa.png" alt="Agent Vision">
</p>

**Network Outputs**: Agent acceleration, attacking (A boolean determining whether the agent is actively attacking anything in front of it)

Each generation the virtual space is simulated for a set amount of time. Things the agents do in this time affect their Score. (A measure of how well they performed at the task I set them)

**Actions that Increase Score**: Attacking an agent from another team, Killing an agent from another team

**Actions that Decrease Score**: Attacking an agent from its team, Receiving damage from any source, Death, Killing an agent from its team

At the end of the simulation time, the fitness of each network is determined (Function of the Score), and the networks are mated together using the NEAT algorithm.

### Readout

<p align="center"> 
<img src="https://i.imgur.com/PSu7R2o.png" alt="Screencap">
</p>

The network on the left of the window shows the topology of the highest scoring agent in the current population. The bottom row of nodes are the network inputs, and the top row are the outputs. The colour of the connections shows the weight sign (Black = positive, Red = negative), and the opacity shows the weight magnitude (More opaque = stronger connection).

The graph at the bottom left shows the maximum score achieved in each generation, for the past X generations.

Each agent is represented with an arrow pointing in the direction it is facing. Above the arrow are two bars showing the health (Red), and energy (Black) of the agent. When the agent is attacking a red dot appears on it. If the attack is damaging another agent a red line is drawn from the red dot to the agent being damaged.

<p align="center"> 
<img src="https://i.imgur.com/Uoa2zaE.png" alt="Agent">
</p>