# Receivers within a scene

The number of receivers in each scene is proportional to the simulation time in InSite, and it is believed that it is not interesting to calculate ray tracing for all the vehicles since there could be too much redundant information. This section first discusses how we chose which cars will be receivers and how we maintained them through the episode; later how they are added and read from the database.

## Receivers selection

The function `traci.vehicle.getIDList()` asks SUMO for the name of all the vehicles current present in the simulation. So the line [simulation.py#L80](https://github.com/lasseufpa/5gm-rwi-simulation/blob/c96c34d86f6a454a0e810758b05667ed143c41c8/rwisimulation/simulation.py#L80) (reproduced below) selects (uniformly) a subset `cars_with_antenna` of size `c.n_antenna_per_episode` of the cars which will be receivers.

```python
cars_with_antenna = np.random.choice(traci.vehicle.getIDList(), c.n_antenna_per_episode, replace=False)
```

The set `cars_with_antenna` is maintained throughout the whole episode, although in future scenes from `cars_with_antenna` could not be present.

The set `cars_with_antenna` is stored in the scene folder inside a JSON file so the cars which were supposed to have antennas could be identified [simulation.py#L118](https://github.com/lasseufpa/5gm-rwi-simulation/blob/c96c34d86f6a454a0e810758b05667ed143c41c8/rwisimulation/simulation.py#L118).

## Creation of the database

The InSite receiver configuration file does not assign a name to a receiver, so we have to use the order of the receivers to identify them. But remember that inside an episode the number of receivers can decrease between scenes, so using only indexes it is not possible to know which car left the scene. So we use the set `cars_with_antenna` to map between the name of the car (object) and the index of the antenna.

As an example, suppose the set `cars_with_antenna` is `['c1', 'c2', 'c3']`, and for the first scene all cars are on the present, so the receivers set will have indexes `[0, 1, 2]`, belonging to `'c1'`, `'c2'` and `'c3'`, respectively. But for a later scene the car `'c2'` is no longer present, so that the receiver set will have indexes `[0, 1]`, but now `0` maps to `'c1'` and `1` no longer maps to `'c2'` but to `'c3'`.

This mapping is done on [todb.py#L73](https://github.com/lasseufpa/5gm-rwi-simulation/blob/c96c34d86f6a454a0e810758b05667ed143c41c8/todb.py#L73) to determine the name of the next receiver index and guarantee consistency in the database.

## Reading from the database

When saving an episode as a NumPy object, we chose not to erase the index of the receiver when it is not present but instead set its data as `np.nan`. But when reading from the database, the order of the receiver reader operation cannot be used for indexing the NumPy object, because again the number of receivers in each scene of an episode is not guaranteed to be the same. To solve this, we assign each receiver of an episode with an id when reading the first scene, when all the receivers are present [convert5gmv1ForBeamSelectionInPython.py#L55](https://github.com/lasseufpa/5gm-data/blob/8be2e3c55767f88ef08095f5358463e5c3799585/convert5gmv1ForBeamSelectionInPython.py#L55).

The line below creates the map between receiver name and id. It is looping over all the objects in the first scene and since not all objects are receivers it is selecting one the ones which are, and storing its name in a list `rec_name_to_array_idx_map`.

```python
rec_name_to_array_idx_map = [obj.name for obj in ep.scenes[0].objects if len(obj.receivers) > 0]
```

Exemplifying, at the end `rec_name_to_array_idx_map` could be `['c2', 'c1', 'c3']`, and if later I want to konw what is the index used for receiver `'c1'` I can call `rec_name_to_array_idx_map.index('c1')` which will return `1`.

This mapping of name to id is used in [convert5gmv1ForBeamSelectionInPython.py#L68](https://github.com/lasseufpa/5gm-data/blob/8be2e3c55767f88ef08095f5358463e5c3799585/convert5gmv1ForBeamSelectionInPython.py#L68) so the index in the output array where the `obj.name` should be stored is identified and eventually stored (in [convert5gmv1ForBeamSelectionInPython.py#L96](https://github.com/lasseufpa/5gm-data/blob/8be2e3c55767f88ef08095f5358463e5c3799585/convert5gmv1ForBeamSelectionInPython.py#L96) or [convert5gmv1ForBeamSelectionInPython.py#L99](https://github.com/lasseufpa/5gm-data/blob/8be2e3c55767f88ef08095f5358463e5c3799585/convert5gmv1ForBeamSelectionInPython.py#L99)).

# SUMO simulation time

The simulation time in SUMO is controlled by three configuration variables: `sampling_interval`, `time_of_episode`, `time_between_episodes` and `n_antenna_per_episode`.

On the start of every episode (including the first one), the simulation "skips" `time_between_episodes` ([simulation.py#L74](https://github.com/lasseufpa/5gm-rwi-simulation/blob/c241fdfeb63398f3609cbde549406ac8765f7865/rwisimulation/simulation.py#L74)). But this is not exactly the time where the episode stats, because we want to guarantee that, at the start of the episode, at least `n_antenna_per_episode` cars are inside the scene. If this requirement is not satisfied right after `time_between_episodes` has passed, the simulation time in SUMO is incremented until it the minimum number of cars is achieved ([simulation.py#L77](https://github.com/lasseufpa/5gm-rwi-simulation/blob/c241fdfeb63398f3609cbde549406ac8765f7865/rwisimulation/simulation.py#L77)). This is the process to define where an episode starts.

Inside an episode, each scene is spaced by `sampling_interval` ([simulation.py#L82](https://github.com/lasseufpa/5gm-rwi-simulation/blob/c241fdfeb63398f3609cbde549406ac8765f7865/rwisimulation/simulation.py#L82)).

An episode ends in either of two situations: `time_of_episode` has passed ([simulation.py#L67](https://github.com/lasseufpa/5gm-rwi-simulation/blob/c241fdfeb63398f3609cbde549406ac8765f7865/rwisimulation/simulation.py#L67)), or all the cars that, in the start of the episode, were selected to hold an antenna (see Receivers within a scene) are not in the scene anymore ([simulation.py#L89](https://github.com/lasseufpa/5gm-rwi-simulation/blob/c241fdfeb63398f3609cbde549406ac8765f7865/rwisimulation/simulation.py#L89)).