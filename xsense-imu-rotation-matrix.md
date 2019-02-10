This article is intended to give detailed information on the definition of the various orientation output modes of the MTi. The output sequence of the elements in the vectors and matrices defined here holds for all interface options (Low-level communication protocol, API, GUI). 

The definition of reference coordinate systems S (sensor), O (object) and L (local) can be found in the MTi User Manual
Quaternion orientation output mode

A unit quaternion vector can be interpreted to represents a rotation about a unit vector n through an angle α.

A unit quaternion itself has unit magnitude, and can be written in the following vector format:

Quaternions are an efficient, non-singular description of 3D orientation and a quaternion is unique up to sign (q=-q). 

An alternative representation of a quaternion is as a vector with a complex part, the real component is the first one, q0.

The inverse (qSL) is defined by the complex conjugate (†) of qLS. The complex conjugate is easily calculated: 

As defined here qLS rotates a vector in the sensor co-ordinate system (S) to the global reference co-ordinate system (L).

Hence, qSL rotates a vector in the global reference co-ordinate system (L) to the sensor co-ordinate system (S), where qSL is the complex conjugate of qSL.
Euler angles orientation output mode

Euler angles describe the rotation of a rigid body by means of three successive rotations in a particular sequence. The Euler angles used are ‘roll, pitch, yaw’, referred to in the literature as Cardan/Tait-Bryan angles.  The sequence of rotations for Euler angles follows the aerospace convention (Z-Y’-X’’ sequence) for rotation from the global reference co-ordinate system (L) to the sensor co-ordinate system (S). 

    ψ = yaw (heading, pan, azimuth) = rotation around ZL, defined from [-180°…180°]
    θ = pitch (elevation, tilt) = rotation around YL’ which is the current Y axis after the first rotation, defined from [-90°…90°]
    φ = roll (bank) = rotation around XL’’, which is the current X axis after the second rotation, defined from [-180°…180º]

NOTE: Due to the definition of Euler angles there is a mathematical singularity when the sensor-fixed x-axis is pointing up or down in the L co-ordinate system (i.e. pitch approaches ±90°). This singularity is not present in the quaternion or direction cosine matrix (rotation matrix) representation. Quaternion and rotation matrix output modes can be used to access these orientation representations respectively.

The Euler-angles can be interpreted in terms of the components of the rotation matrix, RLS, or in terms of the unit quaternion, qLS;

Here, the arctangent (tan-1) is the four quadrant inverse tangent function.

Rotation Matrix orientation output mode

The rotation matrix (also known as Direction Cosine Matrix, DCM) is a well-known, redundant and complete representation of orientation. The rotation matrix can be interpreted as the unit-vector components of the sensor coordinate system S expressed in L-coordinate system. For RLS the unit vectors of S are found in the columns of the matrix, so col 1 is XS expressed in L etc. A rotation matrix norm is always equal to one (1) and a rotation RLS followed by the inverse rotation RSL naturally yields the identity matrix I3.

The rotation matrix, RLS, can be interpreted in terms of quaternions;

or in terms of Euler angles:

As defined here RLS, rotates a vector in the sensor co-ordinate system (S) to the global reference system (L):

It follows naturally that, RSL rotates a vector in the global reference co-ordinate system (L) to the sensor co-ordinate system (S).

For the rotation matrix (DCM) output mode it is defined that:


https://base.xsens.com/hc/en-us/articles/115004491045-Orientation-output-specifications