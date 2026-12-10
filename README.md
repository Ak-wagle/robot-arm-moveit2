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
