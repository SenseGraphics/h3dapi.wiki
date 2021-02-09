The surface nodes are H3D-specific nodes. There are four surfaces
currently implemented in H3D:

  - SmoothSurface
  - FrictionalSurface
  - MagneticSurface
  - DepthMapSurface

This example focuses on the first two. MagneticSurface and
DepthMapSurface tutorials are found at the [Magnetic
lines](Magnetic_lines "wikilink") and [Depth map
surface](Depth_map_surface "wikilink") H3D demo tutorials.

<strong>Learning objective:</strong>

  - Adding surfaces to geometries

## Smooth surface

``` xml
<Shape>
  <Appearance>
    <Material diffuseColor="0.5 0.7 0" />
    <SmoothSurface stiffness="0.6" damping="0.2" />
  </Appearance>
  <Box size="0.1 0.1 0.05"/>
</Shape>
```

As discussed in [A simple scene](A_simple_scene "wikilink"), surface
nodes define the surface properties of a geometry. The SmoothSurface
node in this example defines a smooth surface, with two fields
<em>stiffness</em> and <em>damping</em>, which determines the stiffness
and velocity damping of the surface.

## Frictional surface

``` xml
<Shape>
  <Appearance>
    <Material diffuseColor="0.5 0.7 0" />
    <FrictionalSurface stiffness="1" damping="0" staticFriction="0.8" dynamicFriction="0.2" />
  </Appearance>
  <Box size="0.1 0.1 0.05"/>
</Shape>
```

FrictionalSurface actually inherits from SmoothSurface.
FrictionalSurface has two additional fields to determine frictional
properties: <em>staticFriction</em> defines the friction that is
experienced upon initial movement when resting on the surface, while
<em>dynamicFriction</em> defines the friction that is experienced when
moving along the surface.

## References

  - [H3D::SurfaceNode class
    reference](https://h3d.org/wp-content/uploads/2021/02/H3DAPI_2.4/doc/H3DAPI/html/classH3D_1_1H3DSurfaceNode.html)
