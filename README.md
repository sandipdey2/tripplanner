Agentsville Trip Planner

A multi-agent travel assistant that helps users plan trips to Agentsville.  
The system uses specialized agents that collaborate to research destinations, build itineraries, estimate costs, and generate a complete travel plan.

## Project Structure
.

├── project_starter.ipynb   # Main notebook — entry point for the multi-agent system

├── project_lib.py          # Shared utilities, tools, and helper functions

└── README.mdText
## Features

- Multi-agent architecture for travel planning
- Specialized agents for:
  - Destination research
  - Itinerary generation
  - Budget estimation
  - Activity recommendations
- Tool-calling capabilities
- Structured output for a complete trip plan

## Getting Started

### Prerequisites

- Python 3.10+
- Jupyter Notebook or JupyterLab
- Required packages (install as needed):

```bash
pip install jupyter
# Add other dependencies used in the project (e.g. langchain, langgraph, openai, etc.)Run the Project
Clone the repository:
Bashgit clone https://github.com/sandipdey2/tripplanner.git
cd tripplanner
Open the starter notebook:
Bashjupyter notebook project_starter.ipynb
Run the cells to initialize the agents and generate a trip plan.
