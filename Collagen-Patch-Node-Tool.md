# Collagen Patch Node Tool

This tool is designed to expediate the process of creating a patch of collagen fibers inside of a flat geometry patch.

This tool contains a sub-network that automatically distributes source and food points for a space colonization algorithm. This node can also set up vector fields for controlling the direction of the collagen fibers growth.

## Sub-Network

![sub-network]( https://i.imgur.com/X5sOfX7.png )

### Source Geometry Processes

This network contained in the collagen patch node tool. It takes the base geometry as an input and then scales as defined by the user before converting to a VDB and back to polygons, this step is intended to fix any problems with reversed normals that may cause problems when booleaning at the end of the process.

After that, the shape is wrapped in a bounding box, this bounding box is used to create the attractor points that will be used in the space colonization algorithm to determine the bounds of the growth of the collagen fibers. 

### Node Point Creation Processes

The source node points are created from a basic plane, which is sized to fit the maximum dimensions of the bounding object. You can also adjust the starting angle of the source points across the objext, which will also determine the orientation of the resulting collagen fibers. After the rotations are applied, points are scattered onto the plane, and any points that are scattered outside of the bounds for the collagen growth are removed to prevent excess calculations. 

To initalize the simulation, a front and backwards normal is created from the source plane, this gives the growth directions for the collagen fibers on large. The original scattered points are converted from a single point into a node that is aimed forward relative to the source plane, and a node that is aimed backwards. These are finally merged with the source node points, and fed into a solver for the space colonization simulation. 

### Space Colonization Step

The space colonization simulation runs fairly standard with some small modifications. The first modification is that branching is disabled, the ensures that each fiber is a single length, which is a more accurate structure. The second modification is the addition of a goal vector that applies to each point when it grows, that simply biases the growth vector towards a user defined direction. This is how the points are kept relatively straight but still allowed to jitter based on the point source. Other than that, the solver evaluatres much like a standard space colonization algorithm, more detail on this can be found [here](http://algorithmicbotany.org/papers/colonization.egwnp2007.large.pdf).

## Parameters and Using The Tool

![Parameters](https://i.imgur.com/0c7dqDS.png)

### Patch Settings

The first group of parameters has to do with modifications for the source geometry that defines the shape of the overall patch. 

|Parameter Name|Data Type|Description|
|---:|---|---|
|**Geometry Uniform Scale**| Float | Allows the user to adjust the scale of the object. This is useful if your simulation is taking up too much procesisng power, or to size your object to fit your scene scale (1 unit = 1 m by default|
|**Input Geo Point Separation**|Float|This parameter controls the distance between source points within the volume of the bouding box of the object to be patched. Smaller numbers means more attractor particles|
|**Attractirs Color**|Vector3|The color of the attractor points in the space colonization simulation. Cosmetic, but helpful for visualization|

### Collagen Settings

The second group of parameters controls the growth of the collagen, and the distribution of the initial node points.

|Parameter Name|Data Type|Description|
|---:|---|---|
|**Particle Count**|Int|The total number of particles scattered onto the source plane. Higher numbers means more collagen strands|
|**Source Points Angle**|float|The angle that the source points will be cut through the attractor points, also the angle of the collagen fiber growth|
|**Collagen Color**|Vector3|The color of the collagen strands in the space colonization algorithm. This color will not transfer when the lines are converted to geometry.|

### Simulator Settings

The settings that pertain directly to the space colonization simulation

|Parameter Name|Data Type|Description|
|---:|---|---|
|**Detection Radius**|float|The distance that each attractor will look to find the nearest node|
|**Link Size**|float|The distance between each node in the collagen fiber line|
|**Delete Near**|float|The distance that each node will look for attractors that are too close to continue simulation|
|**Goal Bias**|float|How much or little you want the direction vector to affect the direction of the growth of each new node|

### Wire Information

Information about how the node will display the contents of the simulation and the final results.

|Parameter Name|Data Type|Description|
|---:|---|---|
|**Collagen Radius**|float|The radius of each collagen fiber.|
|**Visualize Lines**|Boolean|Whether the output information is the basic lines of the space colonization simulation, or the final geometry of the overall patch. Having this parameter disabled will take longer to cook each frame but created printable geometry. Having it unchecked will show the colored lines and source points for the space colonization algorithm, this will not produce printable geometry, but it will be much easier to see the results of editing parameters.|

