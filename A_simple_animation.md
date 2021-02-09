<strong>Learning objectives:</strong>

  - animation using time sensor, interpolators and routes
  - DynamicTransform node

## Dynamically-transformed Shape

The full code for this example:

``` xml
<Scene>
  <DynamicTransform DEF="D" angularMomentum="0.12 0.4 0.9">
    <Shape>
      <Appearance>
        <Material DEF="M" />
      </Appearance>
      <Box size="0.1 0.1 0.1" />
    </Shape>
  </DynamicTransform>
  <TimeSensor DEF="T" cycleInterval="5" enabled="true" loop="true" />
  <ColorInterpolator DEF="CI" key ="0 0.333 0.666 1" keyValue="1 0 0, 1 1 0, 0 0 1, 1 0 0"/>
  <PositionInterpolator DEF="PI" key="0 0.25 0.5 0.75 1" keyValue="0 0 0, 0.25 0 0, 0 0 0, -0.25 0 0, 0 0 0"/>
  <ROUTE fromNode="T" fromField="fraction_changed" toNode="CI" toField="set_fraction" />
  <ROUTE fromNode="T" fromField="fraction_changed" toNode="PI" toField="set_fraction" />
  <ROUTE fromNode="CI" fromField="value_changed" toNode="M" toField="diffuseColor" />
  <ROUTE fromNode="PI" fromField="value_changed" toNode="D" toField="position" />
</Scene>
```

Let us focus on this part of the code first:

``` xml
<Scene>
  <DynamicTransform DEF="D" angularMomentum="0.12 0.4 0.9">
    <Shape>
      <Appearance>
        <Material DEF="M" />
      </Appearance>
      <Box size="0.1 0.1 0.1" />
    </Shape>
  </DynamicTransform>
</Scene>
```

We begin with theScene node, which contains a Shape. There is nothing
unfamiliar with the Shape; it is a Box geometry of dimensions
0.1x0.1x0.1. We DEF-ed The Material node as `M` as we would be referring
to this node later. We place the Shape as a child node to
DynamicTransform. DynamicTransform is an H3D-specific grouping node that
also has basic properties to define the rigid body motion of its
children Shape nodes. In this example the <em>angularMomentum</em> of
DynamicTransform is defined causing the Shape in our scene to rotate
continuously. The DynamicTransform node is DEF-ed `D` and will be
referred to later.

![Rotating box using DynamicTransform.](Asimpleanimation.jpg
"Rotating box using DynamicTransform.")

## Animation with time sensor and interpolators

``` xml
  <TimeSensor DEF="T" cycleInterval="5" enabled="true" loop="true" />
  <ColorInterpolator DEF="CI" key ="0 0.333 0.666 1" keyValue="1 0 0, 1 1 0, 0 0 1, 1 0 0"/>
  <PositionInterpolator DEF="PI" key="0 0.25 0.5 0.75 1" keyValue="0 0 0, 0.25 0 0, 0 0 0, -0.25 0 0, 0 0 0"/>
```

We place a TimeSensor, ColorInterpolator and PositionInterpolator in our
scene for the animation. The <em>cycleInterval</em> of TimeSensor is set
to 5 seconds, and will be the length of one time cycle. This cycle is
repeated as we have set <em>loop</em> to true. We also enabled the
TimeSensor. As time passes, the TimeSensor sends out events from its
<em>fraction\_changed</em> field.

The interpolators contain the fields <em>key</em> and <em>keyValue</em>.
The <em>keyValue</em> of each interpolator contains a typed list of
values depending on the interpolator. The ColorInterpolator hence has
<em>keyValue</em> of type MFColor while the PositionInterpolator
<em>keyValue</em> is of type MFVec3f. The <em>key</em> field of both
interpolators indicate the fraction at which each element of
<em>keyValue</em> should be. When we use the TimeSensor with the
interpolators the <em>key</em> values indicate the fraction of the time
cycle e.g. at the start of the time cycle in our example, the value of
ColorInterpolator is red (RGB(1, 0, 0)), at a third (key=0.333) of the
time cycle it is yellow (RGB(1, 1, 0)), at two third (key=0.666) it is
blue (RGB(0, 0, 1)) and at a full cycle (key=1) it is red again. Between
cycle fractions the value is interpolated to the next value in the
<em>keyValue</em> list.

``` xml
  <ROUTE fromNode="T" fromField="fraction_changed" toNode="CI" toField="set_fraction" />
  <ROUTE fromNode="T" fromField="fraction_changed" toNode="PI" toField="set_fraction" />
```

We connect the TimeSensor and interpolators by routing the
<em>fraction\_changed</em> field to the <em>set\_fraction</em> field of
both interpolators.

``` xml
  <ROUTE fromNode="CI" fromField="value_changed" toNode="M" toField="diffuseColor" />
  <ROUTE fromNode="PI" fromField="value_changed" toNode="D" toField="position" />
```

To change the colour and position of the the cube, we route the
<em>value\_changed</em> field of both interpolators to
<em>diffuseColor</em> and <em>position</em> respectively.

![Colors and movement using sensors and
interpolators.](Simpleanimation2.jpg
"Colors and movement using sensors and interpolators.")

## References

  - [H3D::DynamicTransform class
    reference](https://h3d.org/wp-content/uploads/2021/02/H3DAPI_2.4/doc/H3DAPI/html/classH3D_1_1DynamicTransform.html)
  - [H3D::TimeSensor class
    reference](https://h3d.org/wp-content/uploads/2021/02/H3DAPI_2.4/doc/H3DAPI/html/classH3D_1_1TimeSensor.html)
  - [H3D::X3DInterpolatorNode class
    reference](https://h3d.org/wp-content/uploads/2021/02/H3DAPI_2.4/doc/H3DAPI/html/classH3D_1_1X3DInterpolatorNode.html)
