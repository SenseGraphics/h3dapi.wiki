The ToggleGroup node allows users enable or disable the graphics and/or
haptics rendering of its children nodes. It contains the fields
<em>graphicsOn</em> and <em>hapticsOn</em> for this purpose.

<strong>Learning objective:</strong>

  - Using the ToggleGroup node

<!-- end list -->

``` xml
<Scene>
  <ToggleGroup DEF="T">
    <Shape>
      <Appearance>
        <Material diffuseColor="0.5 0.7 0" />
        <FrictionalSurface />
      </Appearance>
      <Box size="0.1 0.1 0.05"/>
    </Shape>
  </ToggleGroup>
  <MouseSensor DEF="M" />
  <ROUTE fromNode="M" fromField="rightButton" toNode="T" toField="hapticsOn" />
  <ROUTE fromNode="M" fromField="leftButton" toNode="T" toField="graphicsOn" />
</Scene>
```

In the example above, we enclose our shape in a ToggleGroup. We also add
a MouseSensor to the scene. <em>rightButton</em> is routed to
<em>hapticsOn</em>, while <em>leftButton</em> is routed to
<em>graphicsOn</em>. Now when the left mouse button is clicked, the
shape is rendered, when the right button is clicked the haptics of the
geometry is rendered.

## References

  - [H3D::ToggleGroup class
    reference](https://h3d.org/wp-content/uploads/2021/02/H3DAPI_2.4/doc/H3DAPI/html/classH3D_1_1ToggleGroup.html)
