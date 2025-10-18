*Added in October 2025 as part of the support from the Digital Competence Centre.*

A new feature that allows users to run multiple scenarios in parallel by distributing simulations across processors, reducing overall runtime when executing many independent simulations.

The parallel execution feature distributes simulation workloads across multiple CPU cores or HPC compute nodes using the Message Passing Interface (MPI) via the mpi4py Python library. Each simulation is executed independently, making the feature ideal for exploring large parameter spaces as part of a sensitivity analysis workflow or batch scenario evaluations.

## Overview

The feature introduces two complementary functions in the illuminator.parallel_scenarios module:

| Function | Description |
|----------|-------------|
| `run_parallel(simlist, create_scenario_files=False)` | Runs a list of pre-configured `Simulation` objects in parallel using MPI. Optionally writes a YAML file for each simulation. |
| `run_parallel_file(scenario_file)` | Expands a multi-parameter scenario YAML file into individual simulations and runs them in parallel. Generates scenario YAML files and a lookup table summarizing parameter combinations. Can be accessed from the cli app via `illuminator scenario run_parallel`|

Both functions internally manage MPI rank assignment and ensure that each process runs a unique subset of the total simulations. If there are more simulations than MPI processes, simulations are distributed evenly across ranks. If fewer simulations exist, extra ranks remain idle.

## Usage

### 1. Using Predefined Simulations

If you already have a list of `Simulation` objects:

```python
from illuminator.engine import Simulation
from illuminator.parallel_scenarions import run_parallel

# Define a list of simulation objects
simlist = [
    Simulation("scenario1.yaml"),
    Simulation("scenario2.yaml"),
    Simulation("scenario3.yaml"),
]

# Run all simulations in parallel (using MPI)
run_parallel(simlist, create_scenario_files=True)
```


## How to run locally

## How to run in DelftBlue