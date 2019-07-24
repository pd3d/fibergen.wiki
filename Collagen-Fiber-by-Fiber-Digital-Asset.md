# Collagen Fiber by Fiber Digital Asset

This tool uses directional vectors to grow a patch of collagen strands fiber by fiber. Using an angle input, it will extrude a custom cross-section along the length of a shape, and rotate it along the length if desired. Using this method, the collagen strands are grown one by one inside the first input.

The sub-network automates the setup and solving of this process when given an input for the patch that is going to be filled with collagen, and a backbone that will extruded along the length of the backbone. The graph is broken into 6 sections that help outline the general process step by step.

**Sections:**
1. Base Geo
2. Source Points Surface
3. Source Points Initialization
4. Patch Solving
5. Geometry Creation
6. Outputs

**Inputs**
1. The geometry to be converted into a patch
2. The shape of the cross section to be swept along the collagen fibers.
3. A field of points that controls the flow of the fibers after initial setup. (Not yet implemented)

![node network](https://i.imgur.com/TdBRqoW.png)

## Mile High overview

This node has the ability to create collagen patches withing an input geometry. It does this by growing a patch of collagen inside of the bounding box of the object, then using objects original geometry to cut out pieces of the collagen that would not have been able to grow inside of it.

When the points are simulating, first a series of points will be sudo randomly distributed in the center of the object to provide the starting locations for the simulation. In the simulation step, a collagen strand is grown inside of the volume that represents the shape (or the bounding box) until it has reached the edge of the geometry, where it will terminate and then use another source point to begin solving for the next strand of collagen.

Once all of the strands are created, the cross section (second input) is swept along the paths to create the output geometry. After which, the shape is exported, the geometry will be booleaned with the original geometry input to create a 

## Base Geo Section
![Base Geo Section](https://i.imgur.com/38uCfWV.png)

This section creates the base volume within which the collagen fibers will be grown. Since the end result will be trimmed down to the geometry's shape, the most efficient way to do this is to grow the collagen fibers inside of the bounding box for the object. This ensures that there will be an even distribution of collagen throughout the end geometry, without and gaps. To do this the geometry is simply converted to it's bounding box, and then made into an SDF volume so that its volume area can be accessed from the code.

## Source Points Surface Section
![Source Points Surface Section](https://i.imgur.com/ZJalsPq.png)

This section creates the surface that will be used to scatter the seed points for the simulation. It starts by making a grid on the XY plane, using the length and width created by the bounding_geometry node in the Base Geo section. This grid is then rotated to a user specified angle, and trimmed to fit the volume created in the Base Geo section. This ensures no points are outside of valid geometry at the start. Finally, the normal and tangent values of the surface is calculated which will be used to drive the growth and jitter direction in the Patch Solving section. Finally this information is piped into the Source Point Initialization Section.

## Source Point Initialization Section
![Source Point Initialization Section](https://i.imgur.com/uZORWpJ.png)

This section uses the grid created in the Source Point Surface step to sudo randomly distribute and initialize the points for the simulation step. The first thing it does is scatter a number of points on the surface created in the previous step. The number of points is determined by a parameter defined by the user, and the distribution is random. Next each point is duplicate, and the points are assigned a growth direction based on the normal and inverse normal of the grid, as defined in the Source Points Surface step. Each point is also assigned a length, which is initialized to 0 by default, and a user defined color and thickness. Finally it pushed the points by a user defined jitter amount along the normal, so that the start section does not leave a clear seam in  the final project.

After the points are initialized, a polygon is created for the first collagen fiber, and it's length is defined by a user defined base and jitter. The first node is also connected to this polygon here.

## Patch Solving Section
![Patch Solving Section](https://i.imgur.com/JNydlZc.png)
![Solver Node](https://i.imgur.com/VEITfZX.png)

This section is where the frame by frame solving process takes place. In the draw_fibers node, a two step simulation takes place. First, a check is done to determine if the next point location will be inside of the shape determined by the SDF volume generated in the Base Geo section. If it isn't the current node is unset, and the rest of the node does not execute. 

Otherwise, a new point is created, and extended along the direction attribute stored on the point. If the length attribute of the node point is determined to be longer than the max length of the primitive, then a new primitive will be created and the next point assigned to it, and the point's length attribute initialized to 0, otherwise the point will be added to the length of the current collagen strand. The new point is set as the current node and the previous node is unset as being a node.

After creating the new point, the next node checks if there is an active node, created by the previous step. If there is, nothing happens, however if not it creates a new active node based on the initial source points and connects it to a new primitive.

After the solving, the point location is offset along the tangent direction, by an amount specified by the user. Finally, the points are relaxed so that none of them are close enough to potentially create overlapping geometry. This information is finally passed to the Geometry Creation Section.

## Geometry Creation Section
![Geometry Creation Section](https://i.imgur.com/TgPwU0s.png)

This node takes the lines created in the Patch Solving Section, and sweeps the cross section from input 2 along the collagen shape. From there it converts it into closed geometry.

After creating the geometry, it must be matched to the shape of the object. Therefore it is passed into a boolean node to remove parts of the geometry that would not fit in the intended patch before being passed to the output node.

## Outputs Section
![Outputs Section](https://i.imgur.com/oFqmnks.png)

This section re-applies the color parameter to the geometry in order to restore that information after it was removed in the previous step.

## Parameters

This node has a section of parameters that the user can modify to groom the growth and shape of the collagen strands.

|Parameter|Descriptions|
|---:|:---|
|Collagen Angle|The angle that the collagen will grow by default|
|Number of Collagen Lines|The number of source points to be scattered|
|Max Length|The average length of the collagen strands|
|Length Jitter|The max amount of length offset (+ or -) for a collagen fiber|
|Collagen Color|The color of the collagen strands|
|Link Size|The distance between each point in the simulation|
|Location Jitter Scale|The max distance of the point jitter offset|
|Seed|The seed for the jitter, can help prevent geometry intersection|
|Relax iterations|The number of times the computer will try to make sure no points are too close to each other. More iterations will be more accurate, but create more chaotic results|
|Twist Amount|The amount of rotation for the cross section to go through along the length of a collagen fiber|
|Reverse Normals|This parameter will flip the normals after creating the collagen tubes, which may be necessary|

## Attributes
These attributes are stored in the geometry of the simulation. They can be accessed by wrangle sops inside of the digital asset, specifically in the Patch Solving Section. This is advanced content, and most users will not need to access these attributes.

|Attribute|Data Type|Detail Level|Description|
|---:|---|---|---|
|Direction|Vector|Point|The growth direction of the collagen from that point. Initially based off of the Normal of the base grid|
|currentLength|float|Point|The length of the collagen fiber the point is a part of, at that point|
|pscale|float|Point|The width of the collagen strand|
|maxLength|float|Primitive|The maximum length of the collagen strand|
|currentPrim|int|Detail|The current strand of collagen being grown|
|currentPt|int|Detail|The last used source point|