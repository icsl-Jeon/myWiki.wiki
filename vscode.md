# c_cpp_properties.json
This can be auto-configured using ROS update C++ properties (Ctrl + p and select it)
Please use this template. Do not add ```"compileCommands": "${workspaceFolder}/build/compile_commands.json"``` at the end of file

```
{
    "configurations": [
        {
            "browse": {
                "databaseFilename": "",
                "limitSymbolsToIncludedHeaders": true
            },
            "includePath": [
                "/home/jbs/catkin_ws/devel/include",
                "/home/jbs/catkin_ws/build/px4_code",
                "/opt/ros/kinetic/include",
                "/home/jbs/catkin_ws/src/ICRA_VCVS_SIM/include",
                "/home/jbs/catkin_ws/src/VINS-Fusion/camera_models/include",
                "/home/jbs/catkin_ws/src/traj_gen_vis_developing/include",
                "/home/jbs/catkin_ws/src/dual_target_tracking_sim/include",
                "/home/jbs/catkin_ws/src/octomap/dynamicEDT3D/include",
                "/home/jbs/catkin_ws/src/image-tracking/include",
                "/home/jbs/catkin_ws/src/minkindr_ros/minkindr_conversions/include",
                "/home/jbs/catkin_ws/src/octomap/octomap/include",
                "/home/jbs/catkin_ws/src/octomap/octovis/include",
                "/home/jbs/catkin_ws/src/poly_traj_gen/include",
                "/home/jbs/catkin_ws/src/Pioneer_run/include",
                "/home/jbs/catkin_ws/src/pose2vel/include",
                "/home/jbs/catkin_ws/src/px4_code/include",
                "/home/jbs/catkin_ws/src/qt_test/include",
                "/home/jbs/catkin_ws/src/rotors_simulator/rotors_control/include",
                "/home/jbs/catkin_ws/src/rotors_simulator/rotors_gazebo_plugins/include",
                "/home/jbs/catkin_ws/src/rotors_simulator/rotors_joy_interface/include",
                "/home/jbs/catkin_ws/src/kiro_simulator/rqt_search_position/include",
                "/home/jbs/catkin_ws/src/target_manager/include",
                "/home/jbs/catkin_ws/src/traj_gen/include",
                "/home/jbs/catkin_ws/src/traj_gen_vis/include",
                "/home/jbs/catkin_ws/src/voxblox/voxblox/include",
                "/home/jbs/catkin_ws/src/voxblox/voxblox_ros/include",
                "/home/jbs/catkin_ws/src/voxblox/voxblox_rviz_plugin/include",
                "/usr/include",
                "/usr/include/x86_64-linux-gnu/qt5",
                "/usr/include/qt4",
                "/usr/include/x86_64-linux-gnu/qt5/QtGui",
                "/usr/include/x86_64-linux-gnu/qt5/QtWidgets",
                "/usr/include/qt4/QtCore",
                "/usr/include/qt4",
                "/usr/include/qt4/QtGui",
                "/usr/include/c++/5/experimental"
            ],
            "name": "Linux",
            "intelliSenseMode": "gcc-x64",
            "compilerPath": "/usr/bin/gcc",
            "cStandard": "c11",
            "cppStandard": "c++14"
        }
    ],
    "version": 4
}
```