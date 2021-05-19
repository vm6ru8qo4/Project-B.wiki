Welcome to the Project-B wiki!

**Grading**

1. 3D Model: 
     1) tower crane
          using visual model provided in class;
     2) environment 
          using low poly road model from assets store;
     3) objects
          using primitive prefabs : cubes and spheres;
2. Physics Model: 
     1) rigid bodies
          crane mast is kinematics, others dynamics;
     2) joints
          hinge joint to connect jib from mast, configurable joint to connect trolley and hook;
     3) colliders
          virtual player-box, cubes-box, spheres-sphere, others-mesh;
3. Operation Control:(scripts)
     1) Box_driver 
          1. driver vision angle control(mouse);
![](https://github.com/vm6ru8qo4/Project-B/blob/code-pics/1-1.png)
          2. trolley position and hook up down limit control(keyboard);
![](https://github.com/vm6ru8qo4/Project-B/blob/code-pics/1-2.png)
          3. jib auto rotation when camera is switch to trolley's and mouse click on object;
![](https://github.com/vm6ru8qo4/Project-B/blob/code-pics/1-3.png)
     2) Free_camera
          > basically same as in-class lab used, y-position control removed, serves as virtual player walking subject to gravity;
     3) CameraCenter
          > basically same as in-class lab used, switching camera between trolley's and virtual player's;
     4) Hoist
          > rewrite in-class code, position control removed, joint distance between hook and object reduced, serves as hook lock subject to gravity;
     5) Detector
          1. object reaching destination detection, check whether objects are hitting the destination platform(box collider);
![](https://github.com/vm6ru8qo4/Project-B/blob/code-pics/5-1.png)
     6) Primitive_Generator
          > basically same as in-class lab used;
4. Lifting Task: 
     1) game: lifting item and releasing to correct destination;
     2) collision detection to check whether the objects are released above the destination;
5. Bonus:
     1) virtual player move control as a work supervisor;
     2) camera switch between trolley and virtual player to get clear on the situation;
     3) auto jib rotation when trolley camera is enabled and mouse click at target object;
6. Events:
     1) github is sometimes inconvenience to use (conflicts between branches and can't be merged);
     2) 