Sound may be included in an H3D scene with the Sound node. In this
example, the sound emits from the tip of the haptics tracker in the
scene.

✅ *This tutorial refers to the source code. You can download it from SVN
at [H3DAPI
Installation\#Source\_repositories](H3DAPI_Installation#Source_repositories "wikilink")
and find it at `H3DAPI/examples/Sound`*

``` xml
<!!-- sound.x3d -->
<Group>
  <IMPORT inlineDEF='H3D_EXPORTS' exportedDEF='HDEV' AS='HDEV' />
  <Viewpoint position="0 0 0.65" />
  <Sound maxFront="0.9" maxBack="0.9" minFront="0.0001" intensity="1" DEF="SOUND" >
    <AudioClip DEF="AUDIO" url="ding.wav" loop="TRUE"/>
  </Sound>
  <ROUTE fromNode="HDEV" fromField="trackerPosition" toNode="SOUND" toField="location" />
</Group>
```

The IMPORT statement imports the active haptics device, HDEV, from
H3D\_EXPORTS. Since we want to refer to the haptics device as HDEV in
our scene, it is imported AS='HDEV'.

The <em>position</em> field of the Viewpoint node merely sets the
position from which we view the scene.

We then include the Sound node, specifying the values of respective
fields. <em>maxFront</em>, <em>maxBack</em>, <em>minFront</em> are
distances that determine the volume of space the sound reaches, while
<em>intensity</em> controls the loudness of the sound in decibels.

The Sound node has a sound <em>source</em> which is an
X3DSoundSourceNode. In this example we use the AudioClip as the source.
The <em>url</em> specifies the filepath to the clip. We set
<em>loop</em> to true, which ensures that the clip repeats itself when
the AudioClip is enabled. We do not need to enable AudioClip as it is
enabled by default.

To model sound emitting from the tip of the haptic device, we route
HDEV's <em>trackerPosition</em> to the <em>location</em> field of the
Sound node. The <em>trackerPosition</em> is a Vec3f of the position of
the device tracker in world coordinates. With ROUTE, the
<em>location</em> is updated to the value of <em>trackerPosition</em>
every time it changes.

## References

  - [H3D::Sound class
    reference](https://h3d.org/wp-content/uploads/2021/02/H3DAPI_2.4/doc/H3DAPI/html/classH3D_1_1Sound.html)
  - [X3D specification: sound
    component](http://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/sound.html)
