*Feature added in October 2025 as part of the support from the Digital Competence Centre.*

The Illuminator allows users to run multiple scenarios in parallel by distributing simulations across processors, reducing the overall runtime when executing many independent simulations.

The parallel execution feature distributes simulation workloads across multiple CPU cores or HPC compute nodes using the Message Passing Interface (MPI) via the mpi4py Python library. Each simulation is executed independently, making the feature ideal for exploring large parameter spaces as part of a sensitivity analysis workflow or batch scenario evaluations.

## Overview

The feature introduces two complementary functions in the `illuminator.parallel_scenarios` module:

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

To launch in parallel with 4 processors, use `mpirun` or your cluster’s job scheduler:
```bash
mpirun -np 4 python run_my_sims.py
```

### 2. Using a Multi-Parameter Scenario File

The Illuminator also supports concurrently running multiple model parameter combinations from a single YAML scenario file. This approach has the upside of performing many simulations without manually creating separate scenario files. This functionality is provided in the function `run_parallel_file(scenario_file)`.

The function:
- Expands all parameter/state combinations automatically
- Writes derived scenario YAMLs to disk (e.g., myscenario_1.yaml, myscenario_2.yaml, ...)
- Executes simulations in parallel; each processor (MPI rank) runs a unique subset of simulations
- Generates a lookup table (scenariotable.csv) summarizing the parameter combinations

To run the simulations defined in a multi-parameter scenario file use `mpirun` or your cluster’s job scheduler:
```bash
mpirun -np 8 illuminator scenario run_parallel myscenario.yaml
```

#### YAML Schema for Multi-Parameters
To define multiple parameter values in a single scenario, use a `multi_parameters` section under each model. Each entry in multi_parameters specifies either a `list` or a `range` of values to iterate over. If you use a range, it must define integer values for the minimum, maximum, and step. Lists can include floating-point numbers. You can vary as many parameters across as many models as you like.

An optional `align_parameters` key under the scenario section specifies how the mulit_parameters should be combined. When set to `True`, the corresponding parameter lists or ranges are combined by index (aligned). This option requires all lists or ranges to be of equal length. When set to `False`, all possible parameter combinations are generated (Cartesian product). If align_parameters is not defined, it is set to False by default.

For example, depending on the `align_parameters` setting, the following example would produce:
- True → Generates 2 scenarios: (1000, 80) and (1500, 90)
- False → Generates 4 scenarios: (1000, 80), (1000, 90), (1500, 80) and (1500, 90)

```yaml
scenario:
  name: "Neighborhood_scenario1"
  start_time: '2007-07-02 00:00:00'
  end_time: '2007-07-02 23:45:00'
  time_resolution: 900
  align_parameters: True

models:
  - name: Battery1
    type: Battery
    parameters:
      max_p: 500
      min_p: -500
      discharge_efficiency: 90
      soc_min: 10
      soc_max: 90
    multi_parameters:
      max_energy: [1000, 1500] # List
      charge_efficiency: range(80, 90, 10) # range (min=80, max=90, step=5)
    inputs:
      ...
    outputs:
      ...
    states:
      ...
```

## Run locally

## Run in DelftBlue