# Receivers within a scene

The number of receivers in each scene is proportional to the simulation time in InSite, and it is believed that it is not interesting to calculate ray tracing for all the vehicles since there could be too much redundant information. This section first discusses how we chose which cars will be receivers and how we maintained them through the episode; and later how they are read from the database.

## Receivers selection

The function `traci.vehicle.getIDList()` asks SUMO for the name of all the vehicles current present in the simulation. So the line [simulation.py#L80](https://github.com/lasseufpa/5gm-rwi-simulation/blob/c96c34d86f6a454a0e810758b05667ed143c41c8/rwisimulation/simulation.py#L80) (reproduced below) selects (uniformly) a subset `cars_with_antenna` of size `c.n_antenna_per_episode` of the cars which will be receivers.

```python
cars_with_antenna = np.random.choice(traci.vehicle.getIDList(), c.n_antenna_per_episode, replace=False)
```

The set `cars_with_antenna` is maintained throughout the whole episode, although in future scenes from `cars_with_antenna` could not be present.

The set `cars_with_antenna` is stored in the scene folder inside a JSON file so the cars which were supposed to have antennas could be identified [simulation.py#L118](https://github.com/lasseufpa/5gm-rwi-simulation/blob/c96c34d86f6a454a0e810758b05667ed143c41c8/rwisimulation/simulation.py#L118).