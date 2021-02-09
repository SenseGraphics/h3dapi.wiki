This example shows the use of MagneticSurface.

✅ *This tutorial refers to the source code. You can download it from SVN
at [H3DAPI
Installation\#Source\_repositories](H3DAPI_Installation#Source_repositories "wikilink")
and find it at `H3DAPI/examples/magneticlines`*

``` xml
<!!-- magneticlines.x3d -->
<Group>
  <Shape>
    <Appearance>
      <Material emissiveColor="1 0 0"/>
      <MagneticSurface />
    </Appearance>
    <LineSet vertexCount="4">
      <Coordinate point="0.1 0.1 0, 0.1 -0.1 0, -0.1 -0.1 0, -0.1 0.1 0"/>
      <HapticsOptions maxDistance="0.15" />
    </LineSet>
  </Shape>
</Group>
```

We create a Shape with LineSet to model the lines in our program. To
simulate magnetic lines, we merely add the MagneticSurface node in
Appearance.

## References

  - [H3D::MagneticSurface class
    reference](https://h3d.org/wp-content/uploads/2021/02/H3DAPI_2.4/doc/H3DAPI/html/classH3D_1_1MagneticSurface.html)
