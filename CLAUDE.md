# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this is

SMMR-Explore (Yu, Tong et al., ICRA 2021): multi-robot exploration in ROS 1 Melodic with Gazebo and TurtleBot3.
Each robot runs its own (modified) Cartographer; robots share submaps, a 2D PointNetVLAD finds matching submaps,
and the MMPF explorer (multi-robot multi-target potential field) picks the goals. An RRT explorer is the baseline.

## Layout (`src/`)

- `mmpf/src/mmpf_node.cpp`: the MMPF explorer, 1 Hz loop: frontier cells -> clusters -> wave-front distance maps ->
  descent of the potential -> `move_base` goal. Ends with "exploration done" after 5 loops without frontier cells.
- `rrt/src/rrt_node_tf.cpp`: the RRT baseline with the same end test (every 100 iterations).
- `smmr_explore_wrapper/scripts/matchStamps2tf_pointnet_map_tf.py`: submap matching between robots. Needs CUDA and
  the authors' weights `model_test.ckpt`, which are not in the repository.
- `m-explore/map_merge`: `map_register` (submap registration) and `map_merge`; `icp_registration`; `graythree`
  (three-level map read by the explorers).
- `turtle3sim` (package name `turtlebot3sim`): worlds, URDF, TEB / costmap / Cartographer parameters, launch files.
- The modified Cartographer is in https://github.com/efc-robot/Cartographer-for-SMMR.

## Build and run

Upstream: `catkin_make` on Ubuntu 18.04 after building the modified Cartographer, then three `roslaunch` commands
(world, SLAM stack, explorer) and a click with RViz "Publish Point".

## Docker (replication files)

- `Dockerfile`: Melodic, Abseil, Ceres, the modified Cartographer, this workspace. No PyTorch, no weights.
  `docker build --network=host -t osrr/efc-robot__smmr-explore:demo .`
- `docker/single_robot_headless.launch`: the upstream single-robot stack without GUI and without the matching node.
- `docker/explorer_headless.launch`: MMPF or RRT with the upstream parameters, without RViz.
- `docker/run_explore.py --env small|large --method mmpf|rrt --limit <sim s>`: one recorded run; sends the start click,
  prints `[demo] RESULT: PASS` when the explorer reports the end of the exploration within the limit.
- `docker/analyze_runs.py <results dir>`: MMPF against RRT over saved runs.
