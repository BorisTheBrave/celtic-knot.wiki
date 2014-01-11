This tutorial explains the basic controls of the plugin. Checkout the [[gallery]] for some suggestions of cool stuff that can actually be done.

# Getting Started

Install the tool as specified in the `README` notes.

First, select any mesh:

![](images/start1.png)

Then run the tool from the Add > Curves Menu or the prompt:

![](images/start2.png)
![](images/start3.png)

Then the cuve is generated, and you can tweak the settings shown in the next section:

![](images/start4.png)

# Tool Settings

![Weave Up And Down](images/weave_up_down.png)

In the generated curve, there will be a crossing of two curves once for every edge in the original mesh. Weave Up and Weave Down control how much the two curves are offset by the normal vector, which ensures that they will not intersect when crossing. For normal meshes, as you follow the curve a long, alternate points will be offset by the up and down figures.

For best effect, you usually want Weave Up and Weave Down to be positive and negative values of approximately the curve thickness - this will ensure that the solid shape just lies over itself when crossing.

![Handle Type](images/handle_type.png)

The handle type can be **auto** or **aligned**. This sets the handle types in the generated path. Specifically, auto instructs Blender to chose the best curve handles for giving a smooth curve, while aligned allows manual overriding (while still enforcing some smoothness). The Crossing Angle and Crossing Strenth below can configure aligned handles further. 

![Crossing Settings](images/crossing.png)

Crossing settings are only used when the aligned handle type is selected above. These control which direction the curve handles point, each time two curves cross over each other (which occurs once for each edge in the original mesh). Here is an example showing how the angles are set for two curves crossing over a vertically aligned edge.

![Crossing example](images/crossing2.png) 

![Thickness](images/thickness.png)

Setting a non-zero thickness simply and sets a circle or that radius as the Bevel Object of the created path, and converts to mesh. This feature is mostly to facilitate previewing, I suggest you put this back to zero when done previewing, as it is much easier to manipulate a Curve object than a Mesh.

**Warning**: Setting a non-zero thickness can be very slow for large meshes.