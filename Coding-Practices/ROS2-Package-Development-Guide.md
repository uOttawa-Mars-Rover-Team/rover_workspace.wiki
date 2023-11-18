# Intro

This tutorial/doc. was written for ROS2 Humble specifically, but it may be applicable to other versions of ROS2.

Additionally, the content of this document is just based on my existing knowledge. It may be wrong in some places, or there may be typos. If you find an error feel free to correct it.

# What Is a ROS Package?

A ROS package allows one to organize related ROS nodes, launch files and resources into a single unit, which is called a "package". These packages usually contain the following: source code, a list of dependencies (which may include other ROS packages and/or source code dependencies (e.g. a specific Python library, etc.)), author information, a description, etc.

Once created, a ROS package can be published for others to use/install. A list of published packages is available on the [ROS Index](https://index.ros.org/).

UORover uses multiple external ROS packages, including the `teleop_twist_joy` package ([source code](https://github.com/ros2/teleop_twist_joy)).

You can think of ROS packages as similar to a Python package (which is usually installed using `pip`), or a Javascript NPM package (which is usually installed using `npm`); they are modular, serve a specific purpose and are reusable/shareable.

# Useful Things to Know

## Package Dependencies

**NOTE:** A useful piece of documentation is at: https://docs.ros.org/en/foxy/Tutorials/Intermediate/Rosdep.html

The dependencies for a ROS package can be listed in its `package.xml` file. Doing so allows for anyone who installs the package to also install its dependencies.

When developing packages within the UORover repo, make sure to list your dependencies within the `package.xml` file. If this isn't done then we may have to waste time finding/fixing uninstalled dependencies when using a package that you wrote.

A package's dependencies can be installed using `rosdep` ([docs](https://docs.ros.org/en/humble/Tutorials/Intermediate/Rosdep.html)) (instructions to install dependencies are listed in the "Common Commands" section), allowing for usage of or development on the package.

### Where?

Package dependencies go within a ROS package's `package.xml` file. This file should have been created when the package was created (using the commands listed below in the "Common Commands" section).

They can be listed within opening and closing `<depend>`, `<test_depend>`, `<exec_depend>`, `<build_depend>` or `<build_export_depend>` tags, depending on their use-case.

If you're not sure which tag to use (e.g. `<depend>` vs. `<exec_depend>`), just use `<depend>`.

### What to List?

Package dependencies may include other ROS packages (e.g. `teleop_twist_joy`), or source code dependencies (e.g. OpenCV).

#### ROS Package Dependencies

When listing another ROS package in a `package.xml`'s dependencies, just include the package's name within a `depend` (or similar) XML tag. For example, to list the `usb_cam` package as a dependency add the following line to the `package.xml` file, within the `<package>` tags:

```
<exec_depend>usb_cam</exec_depend>
```

#### Source Code Dependencies

Source code dependencies include libraries such as OpenCV. These should be listed similarly to the ROS package dependencies.

##### Python

For Python libraries being used as dependencies, a list of identifiers for packages to be listed as dependencies within a `package.xml` file can be found at: https://github.com/ros/rosdistro/blob/master/rosdep/python.yaml.

A library/dependency must exist within this YAML file to successfully be listed as a ROS package dependency (to my understanding, this YAML file is used by `rosdep` when installing dependencies).

For example, if one wanted to list the Python Numpy library as a dependency within a package, then they would ensure it exists within the [YAML file](https://github.com/ros/rosdistro/blob/master/rosdep/python.yaml), and list the corresponding key for the dependency in the `package.xml`:

```
<depend>python3-numpy</depend>
```

You only need to include the `python3-numpy` in this example, not any of the OS specific names (e.g. `dev-python/numpy` for Gentoo), even if you're developing on that OS.

#### Base System Dependencies

To my understanding, base system dependencies are more general system packages (i.e. packages you would usually install with `sudo apt install` on Ubuntu, for example). Similar to the Python dependency list, a list of these dependencies can be found at: https://github.com/ros/rosdistro/blob/master/rosdep/base.yaml

**NOTE:** _Try_ not to duplicate dependencies. For example if working on a project using both the `cv_bridge` package and the Python Numpy library, you don't need to list both in the package.xml, since `cv_bridge` already depends on Numpy, as seen [here](https://github.com/ros-perception/vision_opencv/blob/f2fa8b50f46ea0cda82e60b3c538d14e057199ca/cv_bridge/package.xml#L26).

### Adding New Dependencies

If your package depends a Python or base system dependency that is not listed in either the rosdep `base.yaml` or `python.yaml`, then you can create a PR to the [rosdistro repo](https://github.com/ros/rosdistro/) to have it listed.

## Custom Interface Definitions

ROS has built-in message types, such as the `Twist` [message](https://docs.ros2.org/foxy/api/geometry_msgs/msg/Twist.html), and the `String` [message](https://docs.ros2.org/foxy/api/std_msgs/msg/String.html). These may be published and subscribed to by nodes.

But what if one wants to create a custom message type? Or even a custom service or action type?

This CAN be done. The custom message/service/action definition is called an "interface". Custom interface definitions should be contained within an `ament_cmake` (C++) package (to my understanding, they can't be contained within a `ament_python` package).

For the UORover workspace/repo., we store our custom interface definitions within the `general_interfaces` package (in `src/general_interfaces/`). Look over this if necessary for an example of custom interface definitions.

Instructions on how to create custom interfaces can be found at:

- https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Custom-ROS2-Interfaces.html
- https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Single-Package-Define-And-Use-Interface.html

### Best Practices

If you would like to create a new message/service/action definition to be used in a certain package, please add it to the `general_interfaces` package, which is meant solely to store custom interface definitions. Please use the `general_interfaces` package EVEN IF the package you're working on is a `ament_cmake` (C++) package and you feel as though it can be added within the package itself. We'd like for all the interface definitions to be within 1 package (to possibly make the dependency graph easier).

# Common Commands

## Make a ROS Python Package

In the `src/` folder of the workspace (which stores multiple ROS packages), run the following:

```bash
ros2 pkg create <pkg-name> --dependencies [deps] --build-type ament_python
```

## Make a ROS C++ Package

In the `src/` folder of the workspace (which stores multiple ROS packages), run the following:

```bash
ros2 pkg create <pkg-name> --dependencies [deps] --build-type ament_cmake
```

## Install Dependencies for All ROS Packages

In the root directory of the UORover repo, run the following:

```bash
rosdep install --from-paths src --ignore-src -r -y
```

## Simulate Dependency Installation for All ROS Packages

Add the `-s` flag to rosdep install to simulate the installation, allowing you to see the dependencies that will be installed without actually installing them.

In the root directory of the UORover repo, run the following:

```bash
rosdep install --from-paths src --ignore-src -r -s
```
