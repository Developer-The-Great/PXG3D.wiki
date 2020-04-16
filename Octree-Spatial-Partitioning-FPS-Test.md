# Octree Spatial Partitioning FPS Test

![](https://user-images.githubusercontent.com/37859544/79506940-23c6a900-8037-11ea-8811-1d542ca9aec6.jpg)


An octree can be defined as "an axis-aligned hierarchical partitioning of a volume of 3D world space"[1].
In the context of collision detection, an octree can be used as a broad phase collision detection algorithm to 
determine which colliders in a given physics world are potentially intersecting with one another.
The intersecting test for polyhedra requires a significant amount of computation power and by using these spatial 
partitioning algorithms, we would be able to reduce the amount of intersecting test made.


This method of doing broad phase collision detection is mentioned in ["Real-Time Collision Detection"](https://www.amazon.com/Real-Time-Collision-Detection-Interactive-Technology/dp/1558607323) by Chris Ericson. It is also discussed in the book ["Game-Engine-Architecture"](https://www.amazon.com/Game-Engine-Architecture-Jason-Gregory/dp/1568814135)[2] by Jason Gregory.

### Implementation
The implementation of this octree can be found in the "Physics Engine" class in PXG3D. Its implementation can be found under "PhysicsEngine.cpp" on line 204 - 321.

The PhysicsEngine class has a function pointer called "OptimizeBroadPhase". Any optimizations towards the broad phase can be bound to the function pointer.


### Evaluation proposal
### Implement octree spatial partitioning and comparing the FPS between different amounts of polyhedra

Note: in order to understand how much computation power is saved by using the octree, the FPS will also be compared to 
the brute force method.

### Hypothesis:
Using an octree will definitely save a lot of performance compared to not having the optimization at all.

A brute force method involves checking every single polyhedron with every other polyhedron. Doing this will
have a complexity of O(n^2), where n is the number of polyhedra in the scene. By dividing these polyhedra into 
"blocks", each polyhedron will only be tested with objects that are near enough to it. This would reduce the amount
of intersection test made which will then result in a higher FPS compared to not using an octree.# 

### Evaluation

![](https://user-images.githubusercontent.com/37859544/79503771-080cd400-8032-11ea-81ed-a92fe4a80677.jpg)

From the test results, we can see that when we have a low number of objects (in the test case, 10 objects), the brute force method would cause us to have a slightly higher FPS compared to using an octree. The reason behind this may be due
to the fact that creating this octree does take time and it seems that when we have a relatively low amount of objects, the amount of time saved by using the octree is less than the amount of time used to create it.

But we can also see from the graph that without the octree, there would be a significant frame rate drop as we start increasing the number of objects. Using the octree may have not helped in avoiding this drop, but it definitely helped in reducing the impact. This is clearly visible in the graph when we have 60 objects in the scene. With the octree, we were
able to have 19.4 FPS. Without it, we would only have 3.1 FPS

### Suggestions for further improvements

An important improvement that can be made to this octree is mesh splitting for intersecting nodes. Currently, if 2 polyhedra occupy 2 nodes, each face of each of the polyhedra will be tested with each face of the polyhedra. A solution,
mentioned in "Real-time collision detection" is to split the meshes according to which node it intersects with.


### Sources
[1] Ericson, C. (2004). Real-time collision detection. CRC Press.

[2] Gregory, J. (2018). Game engine architecture. crc Press.


