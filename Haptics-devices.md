H3D allows user access and manipulation of haptics device properties in
X3D and Python via H3DHapticsDevice node. The list of fields and other
nodes that inherit from H3DHapticsDevice can be found at the [H3D
reference
page](https://h3d.org/wp-content/uploads/2021/02/H3DAPI_2.4/doc/H3DAPI/html/classH3D_1_1H3DHapticsDevice.html).
In this example we will use and modify five properties of the haptics
device, namely:

  - <em>trackerPosition</em> - gives the position of the device tracker
    in world coordinates
  - <em>trackerOrientation</em> - gives the orientation of the device
    tracker in world coordinates
  - <em>mainButton</em> - gives `True` if the main button is pressed,
    `False` otherwise
  - <em>secondaryButton</em> - gives `True` if the secondary button is
    pressed, `False` otherwise
  - <em>stylus</em> - inputOutput field of which value is used as the
    graphical representation of the haptics device

The first four fields are outputOnly, thus we may only get their values
but not set them e.g. in Python, we may not use the `setValue` method on
these fields.

<strong>Learning objectives:</strong>

  - getting reference to active haptics device in Python
  - using and manipulating H3DHapticsDevice fields

## Setting the scene

In this tutorial, we will create a very simple pistol-like object, that
shoots bullets of different colours when the buttons of the haptics
device are pressed.

``` xml
<Group>
  <Group DEF="G">
    <SpotLight location="0 2 0" direction="0 -1 0" attenuation="3 0 0"/>
  </Group>
  <PythonScript DEF="P" url="script.py">
    <Group USE="G" containerField="references" />
  </PythonScript>
</Group>
```

In our X3D file, we have a Group node as the topmost node. We also
define a SpotLight and a PythonScript node to the scene graph. Reference
to the Group node is passed to the script. In this script we will:
change the stylus of the haptics device, create the "bullets" in our
scene, and define the behaviour of our "gun" with some routing.

## Changing the look of the stylus

``` python
# script.py
from H3DInterface import *

root, = references.getValue()

di = getActiveDeviceInfo()
if di:
  hd = di.device.getValue()[0]

hd.stylus.setValue( createX3DNodeFromString(" <Group> \
      <Shape> \
        <Appearance><Material /></Appearance> \
        <Sphere DEF=\"PROXY\" radius=\"0.00025\"/> \
      </Shape> \
      <Transform DEF=\"T\" translation=\"0 0 0.025\" rotation=\"1 0 0 -1.570796\" > \
        <Shape> \
          <Appearance><Material /></Appearance> \
          <Cone DEF=\"PROXY\" bottomRadius=\"0.01\" height=\"0.05\"/> \
        </Shape> \
      </Transform> \
    </Group>")[0] )
```

In the Python script we first import the `H3Dinterface` module as usual.
The Group node reference is obtained and stored in the variable `root`.

We call `getActiveDefineInfo` to obtain the DeviceInfo of our scene.
DeviceInfo has a <em>device</em> field that contains a list of the
current active haptics devices. We get the first active haptics device
and refer to it with `hd`. `hd` is of course an H3DHapticsDevice object;
the value of its SFNode-typed <em>stylus</em> field is used as the
visual representation of the haptics device. In this example, we create
a node containing a Shape of Cone geometry and set it as the
<em>stylus</em> value.

## Creating the bullets

``` python
 
# script.py
def bullets():
  l = []
  for x in range(2):
    l.append( createX3DNodeFromString("\
      <ParticleSystem colorKey=\"0\" geometryType=\"LINE\" \
                      particleLifetime=\"2\" enabled=\"true\" \
                      createParticles=\"false\" maxParticles=\"20\" \
                      particleSize=\"0.05 0.05\" lifetimeVariation=\"0\"> \
        <Color containerField=\"colorRamp\" color=\"0 0.5 0.8\" /> \
        <PointEmitter speed=\"0.6\" mass=\"0.00005\" /> \
      </ParticleSystem>")[0] )
  l[1].colorRamp.getValue().color.setValue( [RGB(0.8, 0.5, 0)] )
  return l

bullets = bullets()
em0 = bullets[0].emitter.getValue()
em1 = bullets[1].emitter.getValue()
```

We will model the bullets using a ParticleSystem with a PointEmitter.
The `bullets` function returns a list which contains a ParticleSystem
node as each of its element. The two ParticleSystem nodes differ only in
the colour of the particles. The first node is created with the
<em>color</em> RGB(0, 0.5, 0.8) as specified in the X3D string. The
color of the second ParticleSystem is set using the `setValue` method.

We could have easily added the two ParticleSystems in the X3D file.
Generating the nodes in Python prevents repetitive code. It is of course
a matter of developer preference.

With the `bullets` function, we create the ParticleSystems and get the
references to their <em>emitter</em>s in `em0` `em1`.

``` python
# script.py
class BulPos( TypedField(SFVec3f, SFRotation) ):
  def update( self, event ):
    return event.getValue()*Vec3f(0,0,-1)

bulpos1 = BulPos()
bulpos2 = BulPos()
```

We also define a field class that takes an incoming route of type
SFRotation and returns a product of its value with Vec(0, 0, -1). This
field will be used to ensure that the bullets always move towards the
direction that the haptics device points to. We will route the haptics
device's <em>trackerOrientation</em> to this field, and route the
resulting vector of this field to the <em>direction</em> field of the
"bullets".

We then create two instances of this field, `bulpos1` and `bulpos2`

## Bullet behaviour

``` python
# script.py
hd.trackerPosition.route( em0.position )
hd.trackerPosition.route( em1.position )

hd.trackerOrientation.route( bulpos1 )
bulpos1.route( em0.direction )
hd.trackerOrientation.route( bulpos2 )
bulpos2.route( em1.direction )

hd.mainButton.route( bullets[0].createParticles )
hd.secondaryButton.route( bullets[1].createParticles )

root.addChildren.setValue( bullets )
```

As mentioned, we will need to set up a few routes to define the
behaviour of the "bullets". First, we want the bullets to be emitted
from the haptics device. To do that, the device's
<em>trackerPosition</em> is routed to both the ParticleSystems.

Second, to ensure that the bullets travel in the direction where the
haptics device is pointing, we route <em>trackerOrientation</em> to each
of the two <em>BulPos</em> field instances and each of them are then
routed to each ParticleSystem emitter's <em>direction</em>.

Finally, we route the <em>mainButton</em> and <em>secondaryButton</em>
to each <em>createParticles</em> field. Hence, bullets are only emitted
when any of the buttons is pressed.

## References

  - [H3D::H3DHapticsDevice class
    reference](https://h3d.org/wp-content/uploads/2021/02/H3DAPI_2.4/doc/H3DAPI/html/classH3D_1_1H3DHapticsDevice.html)
  - [H3D::ParticleSystem class
    reference](https://h3d.org/wp-content/uploads/2021/02/H3DAPI_2.4/doc/H3DAPI/html/classH3D_1_1ParticleSystem.html)
  - [H3D::X3DParticleEmitterNode class
    reference](https://h3d.org/wp-content/uploads/2021/02/H3DAPI_2.4/doc/H3DAPI/html/classH3D_1_1X3DParticleEmitterNode.html)

More examples using haptics device properties:

  - [Dynamic transform](Dynamic_transform "wikilink")
  - [Lighting a match](Lighting_a_match "wikilink")
