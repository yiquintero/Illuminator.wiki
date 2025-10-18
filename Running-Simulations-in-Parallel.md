*Added in October 2025 as part of the support from the Digital Competence Centre.*

A new feature that allows users to run multiple scenarios in parallel by distributing simulations across processors, reducing overall runtime when executing many independent simulations.

The parallel execution feature distributes simulation workloads across multiple CPU cores or HPC compute nodes using the Message Passing Interface (MPI) via the mpi4py Python library. Each simulation is executed independently, making the feature ideal for exploring large parameter spaces as part of a sensitivity analysis workflow or batch scenario evaluations.

## Overview

The feature introduces two complementary functions in the illuminator.parallel_scenarios module:

| Function | Description |
|----------|-------------|
| `run_parallel(simlist, create_scenario_files=False)` | Runs a list of pre-configured `Simulation` objects in parallel using MPI. Optionally writes a YAML file for each simulation. |
| `run_parallel_file(scenario_file)` | Expands a multi-parameter scenario YAML file into individual simulations and runs them in parallel. Generates scenario YAML files and a lookup table summarizing parameter combinations. Can be accessed from the cli app via `illuminator scenario run_parallel`|

## How to run locally

## How to run in DelftBlue