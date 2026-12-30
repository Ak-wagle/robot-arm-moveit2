# MoveIt 2 Robot Arm

Tinkering with MoveIt 2 and ROS 2 Jazzy while building a six-axis robotic arm alongside a Udemy course.

## 1. Installation and setup

### Install ROS 2 Jazzy and MoveIt 2

Install ROS 2 Jazzy on Ubuntu 24.04 using the [ROS 2 Jazzy Ubuntu installation guide](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html). Once the ROS 2 apt repository is configured, install the MoveIt 2 binary package:

```bash
sudo apt update
sudo apt install ros-jazzy-moveit
source /opt/ros/jazzy/setup.bash
```

### Configure Cyclone DDS

This workspace uses Cyclone DDS as its ROS middleware, following the [MoveIt 2 binary installation guide](https://moveit.ai/install-moveit2/binary/).

```bash
sudo apt install ros-jazzy-rmw-cyclonedds-cpp
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
```

Set the same RMW implementation in every terminal that launches nodes for this project. To apply it automatically in new Bash terminals, add the `export` line to `~/.bashrc`.

## 2. Create the six-axis arm URDF

This section records the original plain-URDF workflow. For the current model and launch command, see [Section 3](#3-refactor-the-urdf-into-xacro-and-add-a-launch-file).

### Create the robot description package

Starting from the ROS 2 workspace, create the package with the `ament_cmake` build type. Skip the package creation command if you already cloned this repository into `~/ros2_ws/src`, where `my_robot_description/` sits directly under the repository root.

```bash
source /opt/ros/jazzy/setup.bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
ros2 pkg create --build-type ament_cmake my_robot_description
cd my_robot_description
mkdir -p launch rviz urdf
```

Create `urdf/arm.urdf`. Start with two links and one joint, then extend the model to the full six-axis arm using the dimensions and joint specifications in [resources/arm_specs.txt](my_robot_description/resources/arm_specs.txt). The `launch/` and `rviz/` folders are for the package's own launch files and RViz configuration.

In `CMakeLists.txt`, add the install rule before `ament_package()`. This copies the package assets to its share directory during the build. If `launch/` and `rviz/` are still empty in a fresh clone, the `OPTIONAL` clause lets the build proceed without them.

```cmake
install(
  DIRECTORY urdf launch rviz
  DESTINATION share/${PROJECT_NAME}
  OPTIONAL
)
```

### Build the workspace

```bash
cd ~/ros2_ws
source /opt/ros/jazzy/setup.bash
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
```

### Preview the arm in RViz

Install the ROS 2 URDF tutorial package and pass your arm's URDF to its display launch file:

```bash
sudo apt install ros-jazzy-urdf-tutorial
source /opt/ros/jazzy/setup.bash
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
ros2 launch urdf_tutorial display.launch.py \
  model:="$HOME/ros2_ws/src/my_robot_description/urdf/arm.urdf"
```

The launch file opens RViz and the joint-state sliders. Move each slider to check that its joint rotates about the expected axis and that the connected links move with it. This command reads the URDF directly from the source folder, so you can relaunch after editing the file without rebuilding the workspace.

## 3. Refactor the URDF into Xacro and add a launch file

### Split the robot description into three files

The original `arm.urdf` was split into three Xacro files under `my_robot_description/urdf/`. Most of the original arm model carries over directly into `arm.xacro`.

| File | Role |
| --- | --- |
| `my_robot.urdf.xacro` | Main entry point. Includes `common_props.xacro` and `arm.xacro`. |
| `common_props.xacro` | Defines the materials shared by the arm links. |
| `arm.xacro` | Defines the arm links, joints, and physical properties from the original URDF. |

### Create the XML launch file

`my_robot_description/launch/display.launch.xml` expands the main Xacro into URDF and passes it to `robot_state_publisher` as `robot_description`. The launch file also starts:

- `joint_state_publisher_gui` for moving the joints with sliders. It publishes the selected positions on `/joint_states`.
- `rviz2` with `my_robot_description/rviz/urdf_config.rviz` to display the arm. As the sliders move, `robot_state_publisher` uses the joint positions to update the link transforms that RViz displays.

The package install rule in Section 2 makes the `urdf/`, `launch/`, and `rviz/` files available in the installed package.

### Build, source, and launch

```bash
cd ~/ros2_ws
source /opt/ros/jazzy/setup.bash
colcon build --symlink-install
source install/setup.bash
ros2 launch my_robot_description display.launch.xml
```

Move each joint slider and confirm that the corresponding link moves in RViz.

## 4. Configure the robot for MoveIt 2 using the Setup Assistant

The MoveIt Setup Assistant generates a ROS 2 configuration package containing the Semantic Robot Description Format (SRDF), kinematics parameters and other configuration files required for motion planning with the arm.

### Launch the MoveIt Setup Assistant

```bash
cd ~/ros2_ws
source /opt/ros/jazzy/setup.bash
source install/setup.bash
ros2 launch moveit_setup_assistant setup_assistant.launch.py
```

**Important:** Source the workspace before launching the assistant. Otherwise, Xacro may fail to resolve references to the installed `my_robot_description` package, even when the main Xacro file is selected directly. If the package has not yet been built, follow the build steps in Section 3 first. If sourcing was missed, close the assistant, source the workspace and launch it again.

### Start Screen — Load the robot description

1. Select **Create New MoveIt Configuration Package**.
2. Browse to the main Xacro file:

   ```text
   ~/ros2_ws/src/my_robot_description/urdf/my_robot.urdf.xacro
   ```

3. Click **Load Files**. The included Xacro files are expanded into the robot description, and the arm is displayed in the assistant.

### Self-Collisions — Generate the collision matrix

The collision elements already defined in the URDF describe the geometry used for collision checking.

Open **Self-Collisions**, click **Generate Collision Matrix**, and review the generated entries. MoveIt samples robot configurations to identify link pairs for which collision checks can be disabled, reducing unnecessary checks during motion planning. Verify the results before accepting them.

### Virtual Joints — Attach the robot to the world

A virtual joint relates the robot's root link to an external reference frame. It can represent a fixed installation or, with a different joint type, a mobile base.

Open **Virtual Joints**, select **Add Virtual Joint**, and enter:

| Parameter | Value |
| --- | --- |
| Joint Name | `virtual_joint` |
| Child Link | `base_link` |
| Parent Frame | `world` |
| Joint Type | `fixed` |

Click **Save**. A fixed virtual joint represents the stationary base of this arm relative to the world frame.

### Planning Groups — Configure the arm

A planning group identifies the joints and links that MoveIt considers together when planning motion. The arm group contains the six actuated joints.

1. Open **Planning Groups** and select **Add Group**.
2. Set the group name to `arm`.
3. Select `kdl_kinematics_plugin/KDLKinematicsPlugin` as the kinematics solver. KDL provides kinematics calculations for the arm's serial chain, including inverse kinematics.
4. Under the options for adding group components, choose **Add Joints**.
5. Select all six actuated arm joints and click the right-arrow (`>`) button to add them to the group. Do not include the fixed virtual joint.
6. Save the group.

### Launch Files

Open **Launch Files** and keep all the available launch-file options selected for now. This generates the available launch templates for later experimentation, even though not all are needed at this stage.

### Author Information

Enter an author name and email address. These are package metadata fields; use your own details or suitable placeholders (for example, `doodoo` and `doodoo@example.com`).

### Configuration Files — Generate the MoveIt package

1. Open **Configuration Files**.
2. Specify the following package directory inside the workspace source folder:

   ```text
   ~/ros2_ws/src/my_robot_moveit_config
   ```

3. Click **Generate Package** to write the selected configuration and launch files.
4. Open VS Code and verify that the new package has been created alongside the robot description package.

The relevant workspace layout is now:

```text
ros2_ws/
└── src/
    ├── my_robot_description/
    ├── my_robot_moveit_config/
    └── README.md
```

Once the package has been generated successfully, close the Setup Assistant. Controller setup and motion execution are not covered at this stage.

Reference: [MoveIt Setup Assistant tutorial](https://moveit.picknik.ai/humble/doc/examples/setup_assistant/setup_assistant_tutorial.html).


## 5. Launch the manipulator and perform motion planning using MoveIt 2

Once the `my_robot_moveit_config` package has been generated using the MoveIt Setup Assistant, the manipulator can be launched in RViz for motion planning and trajectory execution.

### Modify the generated configuration files

Before launching the manipulator, make the following changes to the generated configuration files inside `my_robot_moveit_config/config/`.

#### 1. Update `joint_limits.yaml`

Open `joint_limits.yaml` and ensure that the maximum velocity and acceleration limits of all joints are represented as floating-point values rather than integers.

For example, change:

```yaml
max_velocity: 1
max_acceleration: 0
```

to:

```yaml
max_velocity: 1.0
max_acceleration: 1.0
```

Repeat this for all six joints and also changing their actual limit values from 0 to 1.0 and make

```yaml
has_velocity_limits: true     has_acceleration_limits: true
```


This is necessary because MoveIt expects these ROS 2 parameters to be of type `double`. Integer values may cause parameter type errors during launch.

#### 2. Update `moveit_controllers.yaml`

Open `moveit_controllers.yaml` and add the following two parameters under `arm_controller` if they are missing:

```yaml
action_ns: follow_joint_trajectory
default: true
```

- `action_ns`: Specifies the action namespace through which MoveIt sends joint trajectories to the controller.
- `default`: Marks this controller as the preferred controller for its associated joints.

MoveIt communicates with the arm controller through the action interface:

```text
/arm_controller/follow_joint_trajectory
```

Missing or incorrect controller configuration can result in successful motion planning but failed trajectory execution.

### Build, source, and launch

After making the necessary changes, build and source the workspace:

```bash
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
```

Launch the MoveIt demonstration:

```bash
ros2 launch my_robot_moveit_config demo.launch.py
```

This launches the MoveIt environment with RViz and the components required for planning and executing trajectories using mock hardware.

### Configure the motion planning interface in RViz

Once RViz is launched, the following settings can be configured.

#### Context

Under the **Context** tab of the MotionPlanning panel:

- Select `OMPL` as the planning library.

OMPL (Open Motion Planning Library) provides sampling-based planning algorithms for finding feasible, collision-free paths within the robot's configuration space.

#### Planning

Under the **Planning** tab, configure the following:

| Parameter | Value |
| --- | --- |
| Planning Group | `arm` |
| Velocity Scaling | `1.00` |
| Acceleration Scaling | `1.00` |
| Start State | Desired initial state |
| Goal State | Desired target state |

A scaling factor of `1.00` allows MoveIt to use up to 100% of the configured joint velocity and acceleration limits.

For initial testing on real hardware, lower scaling factors should be used.

The start and goal poses can also be adjusted using the interactive markers available in RViz.

### Plan and execute the motion

After configuring the start and goal states, use the following options:

- **Plan:** Computes and visualizes a trajectory without executing it.
- **Execute:** Executes the previously generated trajectory.
- **Plan & Execute:** Generates and executes the trajectory in a single operation.

MoveIt calculates a feasible path, time-parameterizes the trajectory, and sends the resulting joint trajectory to the configured arm controller for execution.

### Visualize the planned trajectory

Under the **MotionPlanning** display in RViz, expand the **Planned Path** section.

- Disable **Loop Animation** to prevent the planned motion from being repeatedly animated.
- Enable **Show Trail** to visualize intermediate robot configurations along the planned trajectory.

To specifically observe the end-effector trajectory, navigate to:

```text
MotionPlanning
└── Planned Path
    └── Links
        └── tool_link
            └── Show Trail
```

Enable **Show Trail** for `tool_link`.

Similarly, the trail of the tool link can be enabled under:

```text
MotionPlanning
└── Scene Robot
    └── Links
        └── tool_link
            └── Show Trail
```

This helps visualize the movement of the end effector during trajectory execution.

### Cartesian path planning

Under the **Planning** tab, enable **Use Cartesian Path** to plan linear movement of the end effector in Cartesian space.

The difference between conventional motion planning and Cartesian path planning can be observed by enabling the trail of the tool link and comparing the generated trajectories.

| Conventional Motion Planning | Cartesian Path Planning |
| --- | --- |
| Generally plans in joint configuration space. | Plans the end-effector path in Cartesian space. |
| The end effector may follow a curved or nonlinear path. | The end effector attempts to follow a straight-line path between poses. |
| Greater flexibility in selecting intermediate robot configurations. | More constrained by the required end-effector path. |
| Suitable for general point-to-point motion. | Suitable for linear movements such as insertion, welding and dispensing. |

Cartesian path planning may fail or produce an incomplete trajectory due to:

- Kinematic singularities.
- Joint limits.
- Unreachable intermediate poses.
- Self-collisions or environmental collisions.

A singularity occurs when the manipulator loses the ability to move freely in certain Cartesian directions at a particular joint configuration.

Experiment with different start and goal states, with and without **Use Cartesian Path**, and observe the differences in the trajectory followed by the end effector.

At this stage, the six-axis manipulator is capable of motion planning, trajectory visualization and trajectory execution using MoveIt 2 with mock hardware.

### References

- [MoveIt Quickstart in RViz](https://moveit.picknik.ai/main/doc/tutorials/quickstart_in_rviz/quickstart_in_rviz_tutorial.html)
- [MoveIt Controller Configuration](https://moveit.picknik.ai/main/doc/examples/controller_configuration/controller_configuration_tutorial.html)
- [MoveIt Time Parameterization](https://moveit.picknik.ai/main/doc/examples/time_parameterization/time_parameterization_tutorial.html)


## 6. Integrate a gripper with the manipulator

After successfully configuring and testing the six-axis manipulator with MoveIt 2, the next step is to integrate a gripper as the end effector and configure it for independent motion planning and control.

### Create the gripper Xacro file

Create a new file named `gripper.xacro` inside the `urdf/` directory of the `my_robot_description` package.

The file contains the robot description of the gripper, including:

- Gripper base link.
- Left and right finger links.
- Joint definitions and limits.
- Visual, collision and inertial properties.

### Visualize the gripper independently

During development, the gripper can be visualized independently using the `urdf_tutorial` package.

```bash
ros2 launch urdf_tutorial display.launch.py \
  model:="$HOME/ros2_ws/src/my_robot_description/urdf/gripper.xacro"
```

Use the Joint State Publisher GUI to verify the movement of the gripper fingers, their joint limits and their opening and closing directions.

When visualizing the gripper independently, ensure that the root `<robot>` element contains a valid robot name and that the file is self-contained.

### Integrate the gripper with the arm

Include `gripper.xacro` in the main `my_robot.urdf.xacro` file.

```xml
<xacro:include filename="gripper.xacro"/>
```

Define the joint connecting the arm's `tool_link` to the `gripper_base_link` in the main Xacro file.

```xml
<joint name="gripper_base_joint" type="fixed">
    <parent link="tool_link"/>
    <child link="gripper_base_link"/>
    <origin xyz="0 0 0" rpy="0 0 0"/>
</joint>
```

Adjust the joint origin according to the required mounting position and orientation of the gripper.

The robot name should be defined in the main `my_robot.urdf.xacro` file. Included Xacro files can retain their `<robot>` wrapper and Xacro namespace declaration without defining a separate robot name.

The updated URDF directory structure is:

```text
my_robot_description/
└── urdf/
    ├── my_robot.urdf.xacro
    ├── common_props.xacro
    ├── arm.xacro
    └── gripper.xacro
```

Build, source and launch the robot description to verify the complete assembly.

```bash
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
ros2 launch my_robot_description display.launch.xml
```

### Update the MoveIt configuration using the Setup Assistant

Since the robot description has been modified, the existing MoveIt configuration package must be updated to include the gripper.

Source the workspace and launch the MoveIt Setup Assistant.

```bash
cd ~/ros2_ws
source install/setup.bash
ros2 launch moveit_setup_assistant setup_assistant.launch.py
```

On the Start Screen, select **Edit Existing MoveIt Configuration Package** and load the existing package:

```text
~/ros2_ws/src/my_robot_moveit_config
```

### Self-Collisions — Regenerate the collision matrix

Navigate to the **Self-Collisions** section and click **Generate Collision Matrix**.

Regenerating the collision matrix ensures that the newly added gripper links are considered when determining which link pairs require collision checking.

Review the updated collision matrix before proceeding.

### Virtual Joints

No modifications are required in this section.

Retain the virtual joint created earlier:

| Parameter | Value |
| --- | --- |
| Joint Name | `virtual_joint` |
| Parent Frame | `world` |
| Child Link | `base_link` |
| Joint Type | `fixed` |

### Planning Groups — Add the gripper group

Navigate to **Planning Groups** and click **Add Group**.

Configure the new planning group as follows:

| Parameter | Value |
| --- | --- |
| Group Name | `gripper` |
| Kinematics Solver | None |

Select **Add Joints** and add the following joints:

- `gripper_base_joint`
- `gripper_left_finger_joint`
- `gripper_right_finger_joint`

Save the planning group.

Since the gripper is controlled directly through its finger joint positions, a separate inverse kinematics solver is not required.

The `gripper_base_joint` is a fixed joint and does not require a command or state interface.

The robot now contains two planning groups:

| Planning Group | Purpose |
| --- | --- |
| `arm` | Motion planning for the six-axis manipulator. |
| `gripper` | Opening and closing the gripper fingers. |

### Robot Poses — Define gripper configurations

Navigate to the **Robot Poses** section and create three predefined poses for the gripper.

| Pose Name | Planning Group | Description |
| --- | --- | --- |
| `gripper_open` | `gripper` | Fully opened gripper. |
| `gripper_closed` | `gripper` | Fully closed gripper. |
| `gripper_half_closed` | `gripper` | Intermediate gripper position. |

For each pose:

1. Click **Add Pose**.
2. Enter the pose name.
3. Select `gripper` as the planning group.
4. Adjust the finger joint positions to achieve the desired configuration.
5. Save the pose.

These named configurations can later be selected directly in RViz or accessed programmatically through MoveIt.

### End Effectors — Configure the gripper

Navigate to the **End Effectors** section and click **Add End Effector**.

Configure the following parameters:

| Parameter | Value |
| --- | --- |
| End Effector Name | `gripper` |
| End Effector Group | `gripper` |
| Parent Link | `tool_link` |
| Parent Group | `arm` |

Save the end effector configuration.

This establishes the semantic relationship between the manipulator and the gripper, allowing MoveIt to identify the gripper as the end effector of the arm.

### Passive Joints

No passive joints are configured for the current robot model.

Leave this section unchanged.

### ROS 2 Control URDF Modifications

Navigate to the **ros2_control URDF Modifications** section.

Select the following interfaces:

| Interface Type | Interface |
| --- | --- |
| Command Interface | `position` |
| State Interface | `position` |

Click **Add Interfaces** to update the ROS 2 Control configuration for the actuated joints.

The command interface allows position commands to be sent to the joints, while the state interface provides their current positions.

### Setup ROS 2 Controllers

Navigate to the **ROS 2 Controllers** section and click **Auto Add** to generate the controller configuration for the updated planning groups.

Verify that the following controllers are available:

- `arm_controller`
- `gripper_controller`

Ensure that the gripper controller contains the actuated finger joints and does not attempt to control the fixed gripper base joint.

### Setup MoveIt Controllers

Navigate to the **MoveIt Controllers** section and click **Auto Add**.

This configures the controller interfaces through which MoveIt sends commands for trajectory execution.

A message indicating that no planning group has been configured may appear during the Auto Add operation. Dismiss the message and verify that both the arm and gripper controllers have been generated correctly before proceeding.

If either controller is missing, configure it manually using the corresponding planning group.

### Perception, Launch Files and Author Information

No additional modifications are required in the following sections:

- Perception
- Launch Files
- Author Information

Retain the existing configurations.

### Generate the updated configuration package

Navigate to the **Configuration Files** section.

1. Review the files selected for generation.
2. Click **Generate Package**.
3. Accept the confirmation prompts to overwrite the existing configuration files.
4. Close the MoveIt Setup Assistant once the package has been generated successfully.

Since regenerating the package may overwrite previously modified files, verify the following configurations again:

- `joint_limits.yaml` — ensure numerical joint velocity and acceleration limits are represented as floating-point values.
- `moveit_controllers.yaml` — verify the action namespaces, controller types, default settings and associated joints.
- `ros2_controllers.yaml` — verify the arm and gripper controller configurations.

Refer to Section 5 for the previously applied configuration corrections.

### Build, source and launch the updated manipulator

```bash
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
ros2 launch my_robot_moveit_config demo.launch.py
```

The manipulator, along with the integrated gripper, should now be visible in RViz.

### Test the arm and gripper independently

Under the **Planning** tab of the MotionPlanning panel in RViz:

#### Test the arm

1. Select `arm` as the planning group.
2. Select the current robot state as the start state.
3. Select a predefined goal pose or adjust the goal using the interactive markers.
4. Click **Plan & Execute**.

#### Test the gripper

1. Change the planning group to `gripper`.
2. Select the current state as the start state.
3. Select one of the predefined goal states:
   - `gripper_open`
   - `gripper_closed`
   - `gripper_half_closed`
4. Click **Plan & Execute**.
5. Observe the corresponding movement of the gripper fingers.

Repeat the process with different arm configurations and gripper poses.

At this stage, the six-axis manipulator and its gripper can be controlled independently through their respective MoveIt planning groups using mock hardware.


### Visualize the TF tree

While the manipulator is running, open a new terminal, source the workspace and execute:

```bash
source ~/ros2_ws/install/setup.bash
ros2 run tf2_tools view_frames
```

This generates a PDF containing the TF tree of the complete robot, illustrating the hierarchical relationship between the arm links, gripper links and their respective coordinate frames.

Verify that the gripper frames are correctly connected to the `tool_link` and that the complete TF tree is connected to the `world` frame.

The generated TF tree is available in the `resources/` directory of the `my_robot_description` package for reference.

### Reference

- [MoveIt Setup Assistant](https://moveit.picknik.ai/main/doc/examples/setup_assistant/setup_assistant_tutorial.html)

## 7. Create the bringup package and launch the arm

The `my_robot_bringup` package starts the robot description, ROS 2 controllers, MoveIt and RViz. First, start each component from a separate terminal to see how they connect. Then combine them in `robot.launch.xml`.

### Create the bringup package

From the workspace `src/` directory, create the package and its two subdirectories. The default build type is `ament_cmake`.

```bash
source /opt/ros/jazzy/setup.bash
cd ~/ros2_ws/src
ros2 pkg create my_robot_bringup
mkdir -p my_robot_bringup/config my_robot_bringup/launch
```

Copy the generated ROS 2 controller configuration into the bringup package:

```bash
cp my_robot_moveit_config/config/ros2_controllers.yaml \
   my_robot_bringup/config/ros2_controllers.yaml
```

Add this installation rule to `my_robot_bringup/CMakeLists.txt`, before `ament_package()`:

```cmake
install(
  DIRECTORY config launch
  DESTINATION share/${PROJECT_NAME}
)
```

Leave `launch/` empty until the manual bringup has been tested. In `package.xml`, declare `controller_manager`, `robot_state_publisher`, `xacro`, `rviz2`, `my_robot_description` and `my_robot_moveit_config` as `<exec_depend>` entries.

### Move the ros2_control description into the robot model

From `~/ros2_ws/src`, copy the generated ros2_control Xacro into the description package:

```bash
cp my_robot_moveit_config/config/my_robot.ros2_control.xacro \
   my_robot_description/urdf/my_robot.ros2_control.xacro
```

In the copied file:

1. Remove the opening `<xacro:macro ...>` tag and its matching `</xacro:macro>` tag. Keep the `<robot>` wrapper, Xacro namespace and `<ros2_control>` block.
2. Set the `<ros2_control>` element's `name` attribute to `arm`. This names the hardware component. `arm_controller` remains the controller name in the YAML.
3. Set each joint's initial position to `0.0` for the mock-hardware demo. If the generated file uses expressions such as `${initial_positions['joint1']}`, replace the expressions in the `initial_value` parameters with `0.0`. Remove the old `xacro.load_yaml(...)` property if it is now unused.

Include the copied file inside the main `<robot>` element in `my_robot.urdf.xacro`:

```xml
<xacro:include filename="my_robot.ros2_control.xacro"/>
```

The main robot description now expands to include the ros2_control hardware and joint interfaces. If the generated MoveIt configuration uses a wrapper Xacro that also instantiates the old ros2_control macro, remove that duplicate include and invocation from the wrapper so the expanded robot description contains the control block only once.

### Start the components manually

Build the workspace before opening the four terminals:

```bash
cd ~/ros2_ws
colcon build --symlink-install
```

Run the following in **each** new terminal. Use the Cyclone DDS export if you followed the middleware setup in Section 1.

```bash
source /opt/ros/jazzy/setup.bash
source ~/ros2_ws/install/setup.bash
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
```

#### Terminal 1 — Robot state publisher

Expand the main Xacro and pass the resulting URDF as the `robot_description` parameter:

```bash
ros2 run robot_state_publisher robot_state_publisher --ros-args \
  -p robot_description:="$(xacro "$HOME/ros2_ws/src/my_robot_description/urdf/my_robot.urdf.xacro")"
```

The node publishes the robot description and uses joint states to publish the robot's link transforms.

#### Terminal 2 — Controller manager

Start `ros2_control_node` with the copied controller YAML:

```bash
ros2 run controller_manager ros2_control_node --ros-args \
  --params-file ~/ros2_ws/src/my_robot_bringup/config/ros2_controllers.yaml
```

#### Terminal 3 — Controllers and MoveIt

Start the joint state broadcaster, then the arm and gripper controllers. Wait for each spawner to finish before running the next command. On Jazzy, pass the YAML to the spawners so each controller receives its own parameters.

```bash

ros2 run controller_manager spawner joint_state_broadcaster 
ros2 run controller_manager spawner arm_controller
ros2 run controller_manager spawner gripper_controller

ros2 control list_controllers
```

Confirm that all three controllers are `active`, then launch MoveIt in the same terminal:

```bash
ros2 launch my_robot_moveit_config move_group.launch.py
```

#### Terminal 4 — RViz

Open RViz with the existing description-package configuration:

```bash
ros2 run rviz2 rviz2 \
  -d ~/ros2_ws/src/my_robot_description/rviz/urdf_config.rviz
```

If the MotionPlanning panel is missing, go to **Displays → Add → MoveIt → MotionPlanning**. In the MotionPlanning panel, select **OMPL** as the planning pipeline and `arm` as the planning group. Use the current state as the start state, select a saved goal such as `pose1` or `pose2`, and click **Plan & Execute**.

Once the display is set up, use **File → Save Config As** to save it to:

```text
~/ros2_ws/src/my_robot_bringup/config/my_robot_moveit.rviz
```

### Combine everything in one XML launch file

Create `my_robot_bringup/launch/robot.launch.xml`

Stop the manually started processes, then build and launch the complete bringup:

```bash
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
ros2 launch my_robot_bringup robot.launch.xml
```

Before executing a motion, confirm the three controllers are `active` with `ros2 control list_controllers`. Repeat the arm pose test in RViz, then switch to the `gripper` group and test one of its named poses.

## 8. Move the arm using the MoveIt 2 C++ API

![ROS 2 application architecture highlighting the Commander node and its connection to MoveIt 2](my_robot_description/resources/ROS2%20Application%20with%20Moveit.webp)

The red box highlights the application side of the system. In this section, we focus on the **Commander** block by creating a C++ node that uses `MoveGroupInterface` to send planning and execution requests to MoveIt 2.

### Create the commander package

From the workspace `src/` directory, create an `ament_cmake` package with `rclcpp` as a dependency:

```bash
source /opt/ros/jazzy/setup.bash
cd ~/ros2_ws/src
ros2 pkg create my_robot_commander_cpp \
  --build-type ament_cmake \
  --dependencies rclcpp
```

Add the exercise source file at `my_robot_commander_cpp/src/test_moveit.cpp`. It creates a ROS 2 node named `test_moveit` and spins it in a background thread so it can process callbacks while the main thread plans and executes motions. `MoveGroupInterface` connects the node to MoveIt for the `arm` planning group.

### Configure the build

In `my_robot_commander_cpp/CMakeLists.txt`, keep the existing `find_package(ament_cmake REQUIRED)` and add the following before `ament_package()`. Keep a single `find_package(rclcpp REQUIRED)` entry if it was already generated.

```cmake
find_package(rclcpp REQUIRED)
find_package(moveit_ros_planning_interface REQUIRED)

add_executable(test_moveit src/test_moveit.cpp)
ament_target_dependencies(test_moveit
  rclcpp
  moveit_ros_planning_interface
)

install(TARGETS test_moveit
  DESTINATION lib/${PROJECT_NAME}
)
```

In `package.xml`, keep the existing `rclcpp` dependency and add:

```xml
<depend>moveit_ros_planning_interface</depend>
```

### First test — Move to `pose_1`

For the first version, use `setStartStateToCurrentState()` to plan from the arm's current joint positions and `setNamedTarget("pose_1")` to select the goal. `pose_1` must match a saved state for the `arm` group in the MoveIt configuration. The program calls `plan()` first and sends the plan to `execute()` if planning succeeds.

Build the workspace and start the bringup from one terminal:

```bash
cd ~/ros2_ws
source /opt/ros/jazzy/setup.bash
colcon build --symlink-install
source install/setup.bash
ros2 launch my_robot_bringup robot.launch.xml
```

Once MoveIt and the controllers are running, open a second terminal and run the commander:

```bash
source ~/ros2_ws/install/setup.bash
ros2 run my_robot_commander_cpp test_moveit
```

In RViz, the arm should move to `pose_1` and stay there after the program exits.

### Second test — Move to `pose_1` and return `home`

Extend `test_moveit.cpp` with a second motion. After the first execution call returns, set the start state to the current state again, select `home` as the named target, and compute a new plan. Execute the second plan if planning succeeds.

Keep the bringup running. In the commander terminal, rebuild the C++ package and run the updated executable:

```bash
cd ~/ros2_ws
colcon build --symlink-install --packages-select my_robot_commander_cpp
source install/setup.bash
ros2 run my_robot_commander_cpp test_moveit
```

With both motions successful, RViz shows the arm moving from its current position to `pose_1` and then to `home`.

> The exercise checks the result of each `plan()` call. As written, it attempts the `home` motion even if the first plan or execution fails.

[MoveIt Move Group C++ Interface tutorial](https://moveit.picknik.ai/main/doc/examples/move_group_interface/move_group_interface_tutorial.html)

### Try different goal types in `test_moveit`

The `test_moveit` node in `my_robot_commander_cpp/src/test_moveit.cpp` includes examples of three ways to specify a goal for the `arm` planning group.

| Goal type | MoveIt C++ method | What you specify |
| --- | --- | --- |
| **Named Goal** | `setNamedTarget()` | A saved joint configuration by name, such as `pose_1` or `home`. |
| **Joint Goal** | `setJointValueTarget()` | The target value of each arm joint. For revolute joints, use radians. When passing a vector, follow the planning group's joint order. |
| **Pose Goal** | `setPoseTarget()` | The desired position and orientation of the end effector in a reference frame. MoveIt searches for a joint configuration that reaches that pose. |

Try one goal type at a time. Start from the current robot state, set the target, call `plan()`, and execute the trajectory if planning succeeds. Observe the result in RViz and compare what each goal type lets you specify.

### Try a Cartesian path

Use `computeCartesianPath()` in `test_moveit` to move the end effector along a straight line from its current pose to a nearby waypoint. This is useful for short, controlled motions, such as approaching an object or lifting it a few centimetres.

Start with a small change along one axis and keep the end-effector orientation fixed. Check the fraction of the path that MoveIt computed and execute only if it reached the full requested distance. A Cartesian path can stop partway if an intermediate pose is unreachable or would cause a collision.

#### Visualize the Cartesian path in RViz

1. In **Displays → RobotModel → Links**, uncheck **All Links Enabled**.
2. Expand **tool_link** under **Links** and check **Show Trail**.
3. In **Displays → MotionPlanning → Planning Request**, uncheck **Query Goal State** and **Query Start State** to hide the goal and start previews.
4. Run the Cartesian motion in `test_moveit`. As the arm moves toward the goal, the `tool_link` trail traces the end effector's motion. For a single straight-line move, check that the trail follows the expected line.

### Control the arm and gripper through ROS 2 topics

Create `my_robot_commander_cpp/src/commander_template.cpp` and build it as the `commander` executable. This node accepts commands from the terminal or other ROS 2 nodes and uses the MoveIt 2 C++ API to plan and execute motions for the `arm` and `gripper` planning groups.

The commander keeps the motion logic in reusable methods for named, joint and pose targets, as well as opening and closing the gripper. Each subscription callback reads its message and calls the corresponding method.

| Topic | Message type | What the callback does |
| --- | --- | --- |
| `/open_gripper` | `example_interfaces/msg/Bool` | Opens the gripper for `true` and closes it for `false`. |
| `/joint_command` | `example_interfaces/msg/Float64MultiArray` | Sends the received joint values to the arm's joint-target method. |
| `/pose_command` | `my_robot_interfaces/msg/PoseCommand` | Sends the position, orientation and Cartesian path flag to the arm's pose-target method. |

#### Add the commander executable

In `my_robot_commander_cpp/CMakeLists.txt`, register `src/commander_template.cpp` as the `commander` executable and install it under `lib/${PROJECT_NAME}`. Add `example_interfaces` and `my_robot_interfaces` to the commander's target dependencies alongside `rclcpp` and `moveit_ros_planning_interface`. Declare both new dependencies in `my_robot_commander_cpp/package.xml` as well.

#### Create the custom pose command interface

The joint command uses `Float64MultiArray` from `example_interfaces`. The pose command uses a custom message so that position, orientation and the Cartesian path flag each have a named field.

Create the `ament_cmake` package `my_robot_interfaces` under `~/ros2_ws/src`. Add the message definition at `my_robot_interfaces/msg/PoseCommand.msg`.

```text
float64 x
float64 y
float64 z
float64 roll
float64 pitch
float64 yaw
bool cartesian_path
```

In the interface package's `CMakeLists.txt`, find `rosidl_default_generators` and register `msg/PoseCommand.msg` with `rosidl_generate_interfaces()`. In `package.xml`, declare the `rosidl_default_generators` build tool dependency, the `rosidl_default_runtime` execution dependency and membership in `rosidl_interface_packages`.

In `commander_template.cpp`, include the generated header and define an alias for the message type.

```cpp
#include "my_robot_interfaces/msg/pose_command.hpp"

using PoseCmd = my_robot_interfaces::msg::PoseCommand;
```

Create a subscription to `/pose_command`. In its callback, pass `x`, `y`, `z`, `roll`, `pitch`, `yaw` and `cartesian_path` to the pose-target method. Positions are in metres in the commander's pose reference frame, and roll, pitch and yaw are in radians.

#### Build and run the commander

In the first terminal, build both packages from the workspace root and start the robot bringup.

```bash
cd ~/ros2_ws
source /opt/ros/jazzy/setup.bash
colcon build --symlink-install --packages-up-to my_robot_commander_cpp
source install/setup.bash
ros2 launch my_robot_bringup robot.launch.xml
```

In the second terminal, source the workspace and start the commander.

```bash
source ~/ros2_ws/install/setup.bash
ros2 run my_robot_commander_cpp commander
```

The commander can also be started from the bringup launch file. If the launch file already starts it, skip the second terminal.

#### Test the gripper

In a third terminal, source the workspace. Publish each command once and wait for the motion to finish before sending the next one.

```bash
source ~/ros2_ws/install/setup.bash

# Open the gripper
ros2 topic pub --once /open_gripper example_interfaces/msg/Bool "{data: true}"

# Close the gripper
ros2 topic pub --once /open_gripper example_interfaces/msg/Bool "{data: false}"
```

#### Test a joint command

Publish six joint positions in radians, in the order expected by the `arm` planning group. The values below are an example for the RViz mock-hardware setup. Use values within your configured joint limits.

```bash
ros2 topic pub --once /joint_command example_interfaces/msg/Float64MultiArray \
  "{data: [0.2, -0.3, 0.4, 0.0, 0.2, 0.0]}"
```

Watch the arm in RViz to verify that it reaches the requested joint configuration when planning and execution succeed.

#### Test a pose command and a Cartesian move

Source the workspace in the publishing terminal so ROS 2 can find the custom message type. Check its fields before publishing.

```bash
source ~/ros2_ws/install/setup.bash
ros2 interface show my_robot_interfaces/msg/PoseCommand
```

Send a pose goal with Cartesian mode disabled.

```bash
ros2 topic pub --once /pose_command my_robot_interfaces/msg/PoseCommand \
  "{x: 0.7, y: 0.3, z: 0.4, roll: 3.14, pitch: 0.0, yaw: 0.0, cartesian_path: false}"
```

Once the end effector reaches that pose, change only `y` from `0.30` to `0.32` and enable Cartesian mode. This requests a short straight-line move along the Y-axis while keeping the tool orientation fixed.

```bash
ros2 topic pub --once /pose_command my_robot_interfaces/msg/PoseCommand \
  "{x: 0.7, y: 0.32, z: 0.4, roll: 3.14, pitch: 0.0, yaw: 0.0, cartesian_path: true}"
```

Use the `tool_link` trail in RViz to see whether the end effector followed the expected straight line.