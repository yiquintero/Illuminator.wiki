*Feature added in October 2025 as part of the support from the Digital Competence Centre.*

The Illuminator allows users to run multiple scenarios in parallel by distributing simulations across processors, reducing the overall runtime when executing many independent simulations.

The parallel execution feature distributes simulation workloads across multiple CPU cores or HPC compute nodes using the Message Passing Interface (MPI) via the mpi4py Python library. Each simulation is executed independently, making the feature ideal for exploring large parameter spaces as part of a sensitivity analysis workflow or batch scenario evaluations.

## Overview

The feature introduces two complementary functions in the illuminator.parallel_scenarios module:

| Function | Description |
|----------|-------------|
| `run_parallel(simlist, create_scenario_files=False)` | Runs a list of pre-configured `Simulation` objects in parallel. Optionally writes a scenario YAML file for each simulation. |
| `run_parallel_file(scenario_file)` | Expands a multi-parameter scenario YAML file into individual simulations and runs them in parallel. Generates scenario YAML files and a lookup table summarizing parameter combinations. Can be accessed from the cli app via `illuminator scenario run_parallel <myscenario.yaml>`|

Both functions internally manage MPI rank assignment and ensure that each process runs a unique subset of the total simulations. If there are more simulations than MPI processes, simulations are distributed evenly across ranks. If fewer simulations exist, extra ranks remain idle.

## Usage

### 1. Using Predefined Simulations

If you already have a list of `Simulation` objects:

```python
#run_my_sims.py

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

To launch in parallel, use `mpirun` or your cluster’s job scheduler:
```
mpirun -np 4 python run_my_sims.py
```

### 2. Using a Multi-Parameter Scenario File

#### YAML Schema for Multi-Parameters
To define multiple parameter values in a single scenario, use a `multi_parameters` section under each model. Each entry in multi_parameters specifies either a `list` or a `range` of values to iterate over. You can vary as many parameters across as many models as you like.

When `align_parameters` is set to `True`, the corresponding parameter lists are combined by index (aligned). When set to `False`, all possible combinations are generated (Cartesian product).

The function:
Expands all parameter/state combinations automatically.
Writes derived scenario YAMLs to disk (e.g., myscenario_001.yaml, myscenario_002.yaml, ...).
Executes each simulation on a separate MPI rank.
Generates a lookup table (scenariotable.csv) summarizing the parameter combinations.




## Run locally

## Run in DelftBlue