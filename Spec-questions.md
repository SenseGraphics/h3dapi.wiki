# Ecmascript SAI

## dispose

From spec:

"4.3.7 Disposing of resources

Although not required by the ECMAScript environment because all objects
are automatically disposed, the SAI defines a service request for
explicit disposal. Each host object defined by this specification and
any extension objects provided by a browser shall have a dispose()
function available. This shall dispose of the local handle to the
underlying node. Any further access to that object shall generate an
error."

This should mean than all objects we define, SFNode, SFVec3f, Browser,
etc should have a dispose() method and for any object that the dispose()
method has been called for, any further use of that object should throw
an exception. In section 5 the dispose methods are mapped to functions,
but in section 7 where the types are defined these dispose functions do
not exist.

dispose() it is not available in Xj3D or Octaga(at least not for SFNode
objects)

Test example: Exception\_dispose.x3dv

## Errors/exceptions

In spec 5.2.2 Error types SAI error types are mapped to X3DConstants
properties. These properties are not specified in 7.9.11 X3DConstants.

From spec: "6.4.1 SAIError

ECMAscript implementations of the errors rely on a derived object based
on the SAIError type.

The error types are implemented using the host object X3DException. All
exceptions(errors) defined in this specification shall be implemented as
integer constant properties of the X3DException object. A user may catch
exceptions using the try/catch keywords. 6.4.2 SAI\_BROWSER\_UNAVAILABLE

The error type is implemented as the object NoSuchBrowserException. "

And so on.

Can't find a mention of the X3DException object anywhere else. What
properties does it have(integer property mentioned, what is the name)?
Are all other exceptions such as NoSuchBrowserException a derived object
from X3DException object with the property set to
X3DConstants.SAI\_BROWSER\_UNAVAILABLE\_ERROR? In that case, why a
double name(the object name and the property value?

<code>

`try {`  
`  v = Browser.currentScene.createNode('Shapefff');`  
`} catch(err) {`  
`  if( err == InvalidNodeException ) {`  
`    Browser.print( "Invalid node" );`  
`  }`  
`}`

</code>

Is this how one catches a specific exception? Does not work in any
browser tested.. What is the correct way?

## Node functions

In 5.2.7 the SAI function are mapped to the SFNode functions getName,
getType, getField, getFieldDefinitions and dispose.

In 7.6.5.4 getField and dispose is missing and similar for the others
functions exist but not identical and with other names.

String getNodeName() Array getNodeType() FieldDefinitionArray
getFieldDefinitions()

## Field functions/accessing fields

"7.6 Field services and objects 7.6.1 Common Properties All objects that
represent fields shall have the functions defined in Table 7.9."

What objects are those? The SFVec3f, SFNode, etc types? Xj3D and Octaga
do not have these function on those objects though. If so, how would one
implement that on an SFBool which is just boolean value and not an
object.

## Matrix types

Why is there no matrix field types(SFMatrix3f, SFMatrix4f etc) defined
anywhere in the spec? Instead there is a special Matrix3 and Matrix4
object. What if we have an SFMatrix3f field? Not defined in any tables,
e.g. 6.3.13 SAIFieldType and 6.3.14 SAIFieldValue.

\== Matrix3 and Matrix4 Typoes in Section 7, page 33. Function
multVecMatrix and mulMatrixVec. To change SFVec2f to SFVec3f.

\== Add/Remove root node Table 5.8 in 5.2.6 Root Node Handling is mapped
to X3DScene functions addRootNode and removeRootNode. These are not in
the table of defined functions in 7.4.4. though.

## Other

  - Table 7.80: ComponentInfo -\> ProtoDeclaration
  - How do one get hold of a X3DField object? Where is this object
    defined?

# RigidBodyPhysics

  - What is is the set\_contacts field in RigidBodyCollection for?
      - Maybe to set contact parameters for collisions between two
        objects. Why not set per object then? NxN problem.
  - The same disable.. fields exist in both RigidBodyCollection and
    RigidBody. Which one should be chosen? Our current model is to use
    the one from RigidBody if its autoDisable flag is set to TRUE,
    otherwise the RigidBodyCollection one if its autoDisable flag is set
    to TRUE.
  - RigidBody::finiteRotationAxis and useFiniteRotation. From ODE doc.

void dBodySetFiniteRotationMode (dBodyID, int mode);

This function controls the way a body's orientation is updated at each
time step. The mode argument can be: 0: An "infinitesimal" orientation
update is used. This is fast to compute, but it can occasionally cause
inaccuracies for bodies that are rotating at high speed, especially when
those bodies are joined to other bodies. This is the default for every
new body that is created. 1: A \`\`finite orientation update is used.
This is more costly to compute, but will be more accurate for high speed
rotations. Note however that high speed rotations can result in many
types of error in a simulation, and this mode will only fix one of those
sources of error. int dBodyGetFiniteRotationMode (dBodyID);

Return the current finite rotation mode of a body (0 or 1). void
dBodySetFiniteRotationAxis (dBodyID, dReal x, dReal y, dReal z);

This sets the finite rotation axis for a body. This is axis only has
meaning when the finite rotation mode is set (see
dBodySetFiniteRotationMode).

If this axis is zero (0,0,0), full finite rotations are performed on the
body.

If this axis is nonzero, the body is rotated by performing a partial
finite rotation along the axis direction followed by an infinitesimal
rotation along an orthogonal direction.

This can be useful to alleviate certain sources of error caused by
quickly spinning bodies. For example, if a car wheel is rotating at high
speed you can call this function with the wheel's hinge axis as the
argument to try and improve its behavior.

  - RigidBody inertia and massDensityModel fields. Current
    interpretation, if no massDensityModel set use inertia directly as
    inertia tensor.
  - RigidBody centerOfMass undocumented.
  - RigidBody enabled. What if the rigid body is connected to a joint
    and set to not be enabled.
  - Contact minbounceSpeed -\> minBounceSpeed
  - CollisionCollection - why does in not have frictionDirection. The
    appliedParamater value of "USER\_FRICTION" will be unusable then.
  - CollisionSensor - what exactly is supposed to go into the
    intersections field. All the geometries that are in contact in some
    way?
  - CollisionSensor - collider field is documented as collidables.
  - SingleAxisHingeJoint::axis. Default value us 0 0 0. What does that
    mean?
  - How is the translation and rotation fields in CollidableShape
    supposed to work? We interpret them as local to the coordinate
    system of the rigid body and never updated by the physics system.
  - RigidBody::inertia field. What is all this talk about a 3x2 matrix?
    It is a 3x3 matrix.

<!-- end list -->

  - MotorJoint - functions of axis1Torque, axis2Torque, axis3Torque are
    not specified in spec. Surely readers are not expected to do
    guesswork?
  - Spec says "The sliderForce field value is used to apply a force
    along the axis of the slider in equal and opposite directions to the
    two bodies." I don't see sliderForce listed as a field in
    SliderJoint.
  - Contact::frictionCoefficients undocumented.
  - Contact::frictionDirection and contactNormal default values are the
    same. Shouldn't they be perpendicular to each other?
  - slipFactors -\> slipCoefficients
  - Contact: slipCoefficients undocumented
  - appliedParameters - "FRICION\_COEFFICIENT-2". Spec says "The
    frictionCoefficients values are used". Does this mean that if this
    is not set none of the values in frictionParameters should be used?
    Or does it just mean that the parameter for dir 2 should be used as
    the name suggests.
  - appliedParamters - if the parameter string is not set, what is the
    default parameter? Why is this really needed at all?
  - CollisionCollection: slipFactors undocumented.
  - Contact & CollisionCollection - slipFactors/slipCoefficients???
  - X3DNBodyCollisionSpaceNode - bboxCenter, bboxSize undocumented.
  - What should the behaviour be when only one body specified in a
    joint? Attached to world? In that case, what are angles calculated
    relative to?
  - RigidBody: forces and torques are specified in local or global
    frame?
