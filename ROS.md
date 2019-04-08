# yaml 

**example of yaml file (parameters.yaml)**
```
position_gain: {x: 6, y: 6, z: 6} // namespace: {parameter: value,....}
velocity_gain: {x: 4.7, y: 4.7, z: 4.7}
attitude_gain: {x: 3, y: 3, z: 0.15}
angular_rate_gain: {x: 0.52, y: 0.52, z: 0.18}
```
**This file will be loaded like below in other launch file**
``` 
<rosparam command="load" file="/path/to/parameters.yaml" />
```
**To use them in a node(cpp)**
```
nh.param("position_gain/x")
```