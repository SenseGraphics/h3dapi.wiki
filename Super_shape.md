In addition to the X3D specified geometries, H3DAPI has a SuperShape
node that can create shapes derived from Superformula, a formula used to
describe geometric shapes found in nature. The SuperShape node fields
represent the parameters corresponding to Superformula.

**ℹ️ Info:** More information about Superformula
[here](http://paulbourke.net/geometry/supershape/).

✅ *This tutorial refers to the source code. You can download it from SVN
at [H3DAPI
Installation\#Source\_repositories](H3DAPI_Installation#Source_repositories "wikilink")
and find it at `H3DAPI/examples/SuperShape`*

``` xml
<!!-- SuperShape.x3d -->
<Group>
   <FitToBoxTransform boxCenter="0 0 0" boxSize="0.3 0.3 0.3" 
   uniformScalingOnly="true" active="true">
     <Shape>
       <Appearance>
        <Material diffuseColor="0.7 1 0.7"/>
        <SmoothSurface />
       </Appearance>
       <SuperShape DEF="SS" resolution="128" 
                   ss1_m="6" ss1_a="1" ss1_b="1"
                   ss1_n1="1" ss1_n2="1" ss1_n3="1"
                   ss2_m="3" ss2_a="1" ss2_b="1"
                   ss2_n1="1" ss2_n2="1" ss2_n3="1"  />
     </Shape>
   </FitToBoxTransform>
</Group>
```

![220 px|An example of SuperShape.](Supershape.jpg
"220 px|An example of SuperShape.")

In the example above, the Shape is contained in a FitToBoxTransform
node. The FitToBoxTransform node transforms its children into a
specified region defined by a box. In the code above, Shape is
transformed into a box-region positioned at the origin with sides of
length 0.3m. <em>uniformScalingOnly</em> is set to True so that Shape is
uniformly scaled into the box and <em>active</em> is True to ensure that
the transformation matrix is updated.

The SuperShape is created by specifying the parameters that correspond
to the two formulae making up Superformula. Fields are prefixed with
`ss1_` and `ss2_` to indicate parameters for the first and second
formulae respectively.

## References

  - [H3D::SuperShape class
    reference](https://h3d.org/wp-content/uploads/2021/02/H3DAPI_2.4/doc/H3DAPI/html/classH3D_1_1SuperShape.html)
  - [Supershape in 3D](http://paulbourke.net/geometry/supershape/)
