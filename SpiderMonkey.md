Development notes zone for ECMA SpiderMonkey implementation onto H3D

### Matrix3

Matrix3 is implemented, except these features: setTransform and
getTransform Reason: No current H3D implementation of matrix
decomposition for 3x3 matrices.

## Questions

Matrix3 and Matrix4 Typoes in Section 7, page 33. Function multVecMatrix
and mulMatrixVec. To change SFVec2f to SFVec3f.
