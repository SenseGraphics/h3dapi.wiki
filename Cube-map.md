The example here demonstrates the use of the ComposedCubeMapTexture node
with the `CAMERASPACEREFLECTIONVECTOR` mode of
TextureCoordinateGenerator to model a reflective surface.

✅ *This tutorial refers to the source code. You can download it from SVN
at [H3DAPI
Installation\#Source\_repositories](H3DAPI_Installation#Source_repositories "wikilink")
and find it at `H3DAPI/examples/cubemap/`*

``` xml
<!!-- CubeMap.x3d-->
  <Scene>
    <NavigationInfo type = "NONE" />
    <Viewpoint position="0 0 0.6" />
    <Background
       backUrl  ="../textures/b_arch_00000.png"
       frontUrl ="../textures/f_arch_00000.png"
       leftUrl  ="../textures/l_arch_00000.png"
       rightUrl ="../textures/r_arch_00000.png"
       bottomUrl="../textures/d_arch_00000.png"
       topUrl    ="../textures/t_arch_00000.png"   />
```

The NavigationInfo <em>type</em> is set to `NONE` to disable scene
navigation. The <em>position</em> of Viewpoint is then set to a value
from which the user will observe the scene. Background is then added,
composing of 2D images which are placed at the front, back, left, right,
top and bottom of the scene.

``` xml
<!!-- CubeMap.x3d-->
    <DynamicTransform angularMomentum="0.1 0.25 0">
      <FitToBoxTransform boxCenter="0 0 0" boxSize="0.25 0.25 0.25"
                         uniformScalingOnly="true" active="true">
```

If we run the source code we will see that the shape in our program
rotates in place. This is achievable with the DynamicTransform node. The
value of <em>angularMomentum</em> determines the angular momentum of the
DynamicTransform and its children, causing them to be continually
rotated.

FitToBoxTransform transforms its contents into a box-region of size
specified in <em>boxSize</em> positioned at <em>boxCenter</em>. In this
example, the transformation does uniform scaling to fit its contents
into the box. <em>active</em> is True to enable updates on the
transformation matrix.

``` xml
<!!-- CubeMap.x3d-->
        <Shape>
          <Appearance>
            <Material />
            <ComposedCubeMapTexture>
              <ImageTexture url="../textures/b_arch_00000rot.png"
                            containerField="back"/>
              <ImageTexture url="../textures/f_arch_00000rot.png"
                            containerField="front"/>
              <ImageTexture url="../textures/l_arch_00000rot.png"
                            containerField="left"/>
              <ImageTexture url="../textures/r_arch_00000rot.png"
                            containerField="right"/>
              <ImageTexture url="../textures/t_arch_00000.png"
                            containerField="top"/>
              <ImageTexture url="../textures/d_arch_00000.png"
                            containerField="bottom"/>
            </ComposedCubeMapTexture>
          </Appearance>
```

Shape is then added with its usual Appearance and Material nodes. To
enable cube map environmental texturing, we inlcude an
X3DEnivonmentTexture node as the value to the <em>texture</em> field of
Appearance. In this example we use the ComposedCubeMapTexture node,
which defines a cubic environment map source as an explicit set of
images drawn from individual 2D texture nodes. We use the ImageTexture
as these individual 2D texture nodes, and are assigned to the
<em>back</em>, <em>front</em>, <em>left</em>, <em>right</em>,
<em>top</em> and <em>bottom</em> faces of the cube map respectively.
These images are the same as those defining Background.

Having set up the cube map we proceed to create a reflection of the cube
map environment on our shape.

``` xml
<!!-- CubeMap.x3d-->
          <TexGenGeometry>
            <SuperShape DEF="SS" resolution="128"
                        ss1_m="1" ss1_a="1.1" ss1_b="1.88"
                        ss1_n1="3.41" ss1_n2="-0.24" ss1_n3="19.07"
                        ss2_m="4" ss2_a="1" ss2_b="1"
                        ss2_n1="110" ss2_n2="100" ss2_n3="90"  />
            <TextureCoordinateGenerator mode="CAMERASPACEREFLECTIONVECTOR" />
          </TexGenGeometry>
        </Shape>
      </FitToBoxTransform>
    </DynamicTransform>
  </Scene>
```

To create a reflective surface we disable the default texturing of our
geometry (in this case a SuperShape). Instead of using the default
texture coordinates assigned by H3D, our intention is to texture our
geometry with generated texture coordinates that would simulate
reflection from our cube map. We indicate this to the system with the
TexGenGeometry node. We then generate the texture coordinates by adding
TextureCoordinateGenerator, and set the <em>mode</em> to
`CAMERASPACEREFLECTIONVECTOR`.

![360 px|Reflective appearance created with
ComposedCubeMapTexture.](cubemap.jpg
"360 px|Reflective appearance created with ComposedCubeMapTexture.")

## References

  - [H3D::ComposedCubeMapTexture class
    reference](https://h3d.org/wp-content/uploads/2021/02/H3DAPI_2.4/doc/H3DAPI/html/classH3D_1_1ComposedCubeMapTexture.html)
  - [H3D::TextureCoordinateGenerator class
    reference](https://h3d.org/wp-content/uploads/2021/02/H3DAPI_2.4/doc/H3DAPI/html/classH3D_1_1TextureCoordinateGenerator.html)
  - [H3D::TexGenGeometry class
    reference](https://h3d.org/wp-content/uploads/2021/02/H3DAPI_2.4/doc/H3DAPI/html/classH3D_1_1TexGenGeometry.html)
  - [X3D specification: Cube map environmental texturing
    component](http://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/env_texture.html)
