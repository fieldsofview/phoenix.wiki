# Welcome to the phoenix wiki

Phoenix is a distributed, modular, agent-based simulation platform. It is currently under active development and is being used for simulations at [Fields of View](http://www.fieldsofview.in). We will update more diagrams, design and code constantly. Phoenix is released under the Mozilla Public License.

This wiki is still under construction, so a few pages might not exist, yet. We are constantly making updates to the wiki as and when we push changes to the repository.

## Why did we create Phoenix?
Current agent based platforms, such as MASON, JADE, Repast, Swarm either focus on the number of agents or on the abilities of agents.  The systems we are studying imposed a number of restrictions on us. The following are the key parameters that we used to measure the current agent based platform. They are also the parameters that guided the design for Phoenix.

### ABM Strategic Agents (NOT BDI)
In order for the agents to be more expressive in their behaviour, Phoenix uses strategic agents as against the BDI framework.

### Modular Architecture
Phoenix is designed to have a modular architecture in order to allow the simulation developer to attach or remove modules as per the domain requirements. For example, if the simulation requires agents to use GIS co-ordinates, a module can be added to allow them to work with the GIS system. The modular structure also allows better separation of code and allows for better maintenance and extensibility.

### De-coupled Visualisation
Following the modular and distributed architecture, Phoenix consciously separates visualisation from the main simulation process. Often, visualisation is tightly coupled to the simulation engine, this results in huge speed reductions. Therefore, we have separated the two in our system. This also allows one to develop different types of visualisation for the same simulation.

### Distributed and scalable
In order to run large scale simulations, Phoenix has a distributed architecture where more than one machine is able to run the same simulation. Unlike a MPI system, Phoenix allows specific functional definitions for each of the connected nodes. This allows us to define distributed systems where some machines can be configured to perform specific tasks. For example, in a GIS enabled simulation one of the machines can be added as a dedicated GIS server or in a traffic simulation, one specific machine can be designated to handle all the pedestrians.
