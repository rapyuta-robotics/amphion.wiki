## Usage
```
import { ClassName } from `amphion`;

const vizInstance = new ClassName(
  ros,
  '/topicName',
  options
);

viewer.addVisualization(vizInstance);
```
For the full syntax on viewer and ros, checkout [the basic example](https://github.com/rapyuta-robotics/amphion/blob/devel/examples/basic/index.es6) in examples folder

## Available classes

### CollisionObject
**Message type**  
`moveit_msgs/CollisionObject`  
<br /><br />

### DisplayTrajectory
**Message type**  
`moveit_msgs/DisplayTrajectory`  
<br /><br />

### PlanningScene
**Message type**  
`moveit_msgs/PlanningScene`  
<br /><br />

### PointCloud
**Message type**  
`sensor_msgs/PointCloud2`  
<br /><br />

### Polygon
**Message type**  
`geometry_msgs/PolygonStamped`  
<br /><br />

### Pose
**Message type**  
`geometry_msgs/PoseStamped`  
<br /><br />

### PoseArray
**Message type**  
`geometry_msgs/PoseArray`  
<br /><br />

### Tf
**Message type**  
`tf2_msgs/TFMessage`, `tf/tfMessage`  
<br /><br />

### RobotModel
<br /><br />

### MarkerArray
**Message type**  
`visualization_msgs/MarkerArray`  
<br /><br />

### LaserScan
**Message type**  
`sensor_msgs/LaserScan`  
<br /><br />

### Map
**Message type**  
`nav_msgs/OccupancyGrid`  
<br /><br />

### Odometry
**Message type**  
`nav_msgs/Odometry`  
<br /><br />

### Path
**Message type**  
`nav_msgs/Path`  
<br /><br />

### Image
**Message type**  
`sensor_msgs/Image`  
<br /><br />

### Marker
**Message type**  
`visualization_msgs/Marker`
<br /><br />

### Interactive Marker
**Message type**  
`visualization_msgs/InteractiveMarkerInit`

`visualization_msgs/InteractiveMarkerUpdate`

`visualization_msgs/InteractiveMarkerFeedback`

**Signature**
```js
new Amphion.InteractiveMarkers(
  ros,
  initTopicName,
  { camera, orbitControlsToDisableWhileDragging, renderer, scene },
  {
    feedbackTopicName: {
      name: "string",
      messageType: "visualization_msgs/InteractiveMarkerFeedback"
    },
    updateTopicName: {
      name: "string",
      messageType: "visualization_msgs/InteractiveMarkerUpdate"
    }
  }
);
```
