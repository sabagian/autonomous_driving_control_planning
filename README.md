# Highway Driving 🏎️

This project has been developed during the course Planning and Decision Making for Autonomous Robots (PDM4AR) at ETH Zurich


The goal of the project was to implement a planning (and control) stack for an autonomous vehicle, so that it can navigate safely and efficiently on highways with mixed traffic(i.e. you are surrounded by human drivers).

Specifically, given a desired lane, the planning stack needed to perform the lane changing maneuver without colliding with other road users. 
Just like driving in real life, only the current states of other vehicles is observable, but the exact action or policy others plan to take is unknown.

<table>
  <tr>
    <td><img src="docs/img/gif1.gif" alt="Spaceship Dynamics" width="80%"/></td>
    <td><img src="docs/img/gif2.gif" alt="Spaceship Dynamics" width="80%"/></td>
  </tr>
</table>

#### Simulation loop
The agent interface is inside the `exercises/ex12/agent.py` file.

At the beginning of the simulation, the method `on_episode_init` is called.
This provides valuable "static" information to the agent (e.g., agent's name, map, the desired lane). 

The simulation then enters a loop, where at each time step the simulator calls the method `get_commands`.
The method `get_commands` receives the latest "sensed" observations by the agent and is expected to return control commands.

The observations are computed assuming a 2D Lidar sensor with 360 fields of view. 
This means that they contain information only about the non-occluded players.

The observations included the states and the occupancies of the visible vehicles. The perceived states are noiseless.

### Vehicle model
The vehicle is modeled via a kinematic bicycle model (see [here](https://github.com/idsc-frazzoli/dg-commons/blob/master/src/dg_commons/sim/models/vehicle.py#L197) the dynamics equation).


The specific `VehicleState`, `VehicleCommands`, `VehicleGeometry`, and `VehicleParameters` of the vehicle are implemented according to the [dg-commons](https://github.com/idsc-frazzoli/dg-commons) library.

Note that the simulator will enforce the following constraints:
- **Actuation limits**: The acceleration limits can be found in the `VehicleParameters` object.
- **State constraints**: The speed and steering limits of the vehicle can be found in the `VehicleParameters` object.

If the actuation limits are violated, the simulator will clip the actuation to the limits.
If state constraints are violated, the simulator will set the commands to zero (unless they help to return within the physical constraints).

### Map Structure and Dataset
The planning stack has been tested on real traffic scenarios from the [commonroad](https://commonroad.in.tum.de/) dataset. Look at the definition and supported methods of the [lanelet](https://cps.pages.gitlab.lrz.de/commonroad/commonroad-io/api/scenario.html#commonroad.scenario.lanelet.Lanelet) and the [lanelet network](https://cps.pages.gitlab.lrz.de/commonroad/commonroad-io/api/scenario.html#laneletnetwork-class). 

The agent can access the current lanelet network from the input of `on_episode_init` with `init_sim_obs.dg_scenario.lanelet_network`. `lanelet_network.find_lanelet_by_position` might be used to locate the agent on the lanelet network, and extract a specific lanelet with method `lanelet_network.find_lanelet_by_id`. 

The access to the goal lane is given in the input of `on_episode_init` with `init_sim_obs.goal.ref_lane`. It is possible to either access the lane centerline and the lane width from `init_sim_obs.goal.ref_lane.control_points` or find the corresponding CommonRoad lanelet with `lanelet_id = lanelet_network.find_lanelet_by_position([control_points[1].q.p])[0][0]`. 


### Performance Optimization

The following criteria have been considering when optimizing performance: 
- **1.Collision Rate**: The vehicle should not crash into any vehicle or road boundary;
- **2.Success Rate**: The vehicle should reach the goal lane during a limited time
- **3.1 Risk**: The vehicle should not be threatening to other road users, evaluated by the minimum time-to-collision of your trajectory. The time-to-collison is defined as the minimum time for you to collide with any other vehicles, if both of you keep the current velocity. Exact shape of the vehicles are used for computation.
- **3.2 Lane Changing Time**: The vehicle should reach the goal lane as soon as possible.
- **4.1 Compliance to the Lane Structure**: The vehicle heading should not deviate too much from the lane direction;
- **4.2 Compliance to the speed limit**: The vehicle should not drive too fast or too slow on the highway;
- **4.3 Discomfort**: The trajectory should be comfortable. This is measured by the root of mean square of the acceleration(frequency-weighted according to ISO 2631);
- **4.4 Computation**: The vehicle should on average take as little as possible to compute new commands.

You can find a precise definition of the performance criteria in `exercises_def/ex12/perf_metrics.py`.

## Run a test

Run the exercise with:
```shell
python3 [path/to/]src/pdm4ar/main.py --exercise 12
```
or:
```shell
python3 [path/to/]src/pdm4ar/main.py -e 12
```


