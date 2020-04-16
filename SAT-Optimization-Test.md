# **SAT Optimization Test**

## **Summary**

The separating axis theorem states that "given two convex sets A and B, either the
two sets are intersecting or there exists a separating hyperplane P such that A is on
one side of P and B is on the other"[1].

This theorem is very useful in implementing intersection tests between convex polyhedra.

In order to test if two polyhedra are intersecting, the following axes must be tested:
* Axes parallel to face normals of object A
* Axes parallel to face normals of object B
* Axes parallel to the vectors resulting from the cross products of all edges in
A with all edges in B

In my personal research, I have found two methods of face normal testing:

### Finding the separating axis by projecting meshes to normals

![](https://user-images.githubusercontent.com/37859544/79471121-7cc81a00-8002-11ea-8a23-a7f6b39a49d4.jpg)

Figure 1.1 A visual demonstration on how to find the separating axis by projecting meshes to normals works. Taken
from "Real-Time Collision Detection" by Chris Ericson.

This method was mentioned in the book ["Real-Time Collision Detection"](https://www.amazon.com/Real-Time-Collision-Detection-Interactive-Technology/dp/1558607323), authored by Chris Ericson. It involves 
doing the following: 

For each faces normal of one of the polyhedrons being tested, we find the following variables:
* ra : the result of projecting the vector coming from the center of convex polyhedron A towards the furthest vertex in the direction of the normal to the face normal;
* rb : the result of projecting the vector coming from the center of convex polyhedron B towards the furthest vertex in the direction of the normal, projected into the face normal.
* d  : the result of projecting the vector coming from the center of convex polyhedron A towards the center of convex polyhedron B, projected into the face normal.

A separating axis is found if the sum of 'ra' and 'rb' is less than d.

### Finding the separating axis by extreme point projection

![a presentation slide from the GDC conference talk "Physics for Game Programmers: The Separating Axis Test between Convex Polyhedra"](https://user-images.githubusercontent.com/37859544/79470862-31ae0700-8002-11ea-917f-6d1bc34cb19a.jpg)

Figure 1.2 a presentation slide from the GDC conference talk "Physics for Game Programmers: The Separating Axis Test between Convex Polyhedra" by Dick Gregorius.

This method, on the other hand, was mentioned in a GDC conference titled ["Physics for Game Programmers: The Separating Axis Test between Convex Polyhedra"](https://gdcvault.com/play/1017646/Physics-for-Game-Programmers-The). It was also mentioned in a tutorial by Randy Gaul titled ["How to Create a Custom 2D Physics Engine: Oriented Rigid Bodies"](https://gamedevelopment.tutsplus.com/tutorials/how-to-create-a-custom-2d-physics-engine-oriented-rigid-bodies--gamedev-8032) [2].
It involved doing the following:
For each faces normal of polyhedron A, do the following [3]:
1. Find d: the result of projecting the opposite direction of the normal to the furthest vertex in polyhedron B in the direction of the opposite direction of face the normal.
2. A separating axis is found if d is bigger than zero.

### Implementation
These methods can be found in the "PhysicsEngine" class in  PXG3D. Its implementation can be found under "PhysicsEngine.cpp" on line 204 - 321.

In the PXG, each GameObject has a PhysicsComponent. The Physics Component then stores the PhysicsColliders that 
the GameObject has. 

The PhysicsCollider is a base class for all colliders that will be implemented in the engine. For now, all
polyhedra will be considered a ConvexCollider.

### Evaluation proposal: 
### Implement SAT in PXG3D and compare the FPS of 2 methods of face normal separation axis testing.


### Evaluation:

In order to test this, I instantiated 500 pairs of polyhedra and used both methods to test for a collision.

Hypothesis: Before testing the performance of both of these methods, I assumed that **"separating axis by extreme point projection"** would most likely be faster. The following paragraph is my reasoning behind this guess:

Both methods involve iterating through all of the vertices of one of the polyhedra and checking its furthest vertex in a certain direction (This function would be further known as "GetSupportPoint()"). In **"Finding the separating axis by projecting meshes to normals"**, GetSupportPoint() would get called twice for every face normal. One for polyhedron A and one for polyhedron B. But in the case of **"separating axis by extreme point projection"**, GetSupportPoint() is only called once.

To conclude my hypothesis, although both algorithms have a complexity of O(n) (Best case of O(1) and a worst-case of O(n)), where n is the number of face normals one polyhedron has, it should decrease the amount of time it takes to test
one face normal.

The Results:

![](https://user-images.githubusercontent.com/37859544/79486466-097cd300-8017-11ea-8267-8779c43b1352.jpg)


Based on the results, we can see a significant decrease in the time taken to check the collisions when using the extreme point projection method. We can also see that the time taken to check these collisions were essentially halved. This does make sense due to the fact that for every face normal check, instead of calling GetSupportPoint() twice, we would only call it once using the extreme point projection method.

### Further Improvements:
Currently, the edge-edge test is performed with a brute force method. (Checking every edge of polyhedron A with every edge of polyhedron B. A method to optimize this using gauss maps was mentioned in the GDC talk mentioned before.


### Sources:

[1] Ericson, C. (2004). Real-time collision detection. CRC Press.

[2] Gaul, R. (2003). How to Create a Custom 2D Physics Engine: Oriented Rigid Bodies. Retrieved from https://gamedevelopment.tutsplus.com/tutorials/how-to-create-a-custom-2d-physics-engine-oriented-rigid-bodies--gamedev-8032

[3] Gregorius, D. (2013).Physics for Game Programmers: The Separating Axis Test between Convex Polyhedra.Retrieved from https://gdcvault.com/play/1017646/Physics-for-Game-Programmers-The












