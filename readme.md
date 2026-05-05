# mocap-interpolation
# CSCI 520 Assignment 2
## Shreya Shriram

## How to Run
```
make

./interpolate 131-dance.asf 131_04-dance.amc b e 20 output/131_04-dance-be-N20.amc

./mocapPlayer
```

## Controls
- Load Skeleton: select `.asf` file
- Load Motion: select `.amc` file (load two motions to superimpose)

## What I Implemented

### Euler to Rotation Matrix
Converted ZYX Euler angles (degrees) to a 9-element row-major rotation matrix in `Euler2Rotation` using the standard composition R = Rz · Ry · Rx. Each elementary matrix is built from sin/cos of the radian-converted angle.

### Euler and  Quaternion Conversions
`Euler2Quaternion` builds the rotation matrix via `Euler2Rotation`, calls the provided `Matrix2Quaternion` utility, then normalizes. `Quaternion2Euler` inverts this: quaternion to rotation matrix to `Rotation2Euler`.

### Bezier Euler Interpolation
Cubic Bézier curves are constructed segment by segment using the 1/3-factor tangent rule from Shoemake. For each keyframe pair (p_n, p_{n+1}):
- Outgoing control point: `a_n = p_n + (1/3)(p_n - p_{n-1})`
- Incoming control point: `b_{n+1} = p_{n+1} - (1/3)(p_{n+2} - p_{n+1})`

### SLERP Quaternion Interpolation
Each bone's Euler angles are converted to quaternions at the keyframes. Intermediate frames use SLERP, interpolating along the shortest geodesic arc on the unit quaternion sphere. The dot-product sign is checked to enforce shortest-path interpolation; near-parallel quaternions (dot > 0.9995) fall back to normalized LERP for numerical stability. Root position uses standard LERP.
 
### Bezier SLERP Quaternion Interpolation
Control quaternions are computed via the `Double(p, q) = 2(p·q)q − p` reflection formula:
- `a_n = Slerp(1/3, q_n, Double(q_{n-1}, q_n))`
- `b_{n+1} = Slerp(1/3, q_{n+1}, Double(q_{n+2}, q_{n+1}))`
 
Intermediate frames use `DeCasteljauQuaternion`, replacing LERP with SLERP at each level of the De Casteljau pyramid. Root position uses Bezier Euler.

## Graphs

<table>
  <tr>
    <td><img src="output/graph1_linear_vs_bezier_euler.png" width="300"/><br/><em>Graph #1</em></td>
    <td><img src="output/graph2_slerp_vs_bezier_slerp.png" width="300"/><br/><em>Graph #2</em></td>
  </tr>
  <tr>
    <td><img src="output/graph3_linear_euler_vs_slerp.png" width="300"/><br/><em>Graph #3</em></td>
    <td><img src="output/graph4_bezier_euler_vs_bezier_slerp.png" width="300"/><br/><em>Graph #4</em></td>
  </tr>
</table>


**Graph 1 & 2 (lfemur, X-axis, frames 600–800):** Linear Euler and SLERP both produce visible kinks at every keyframe boundary — the curve changes direction abruptly because these methods are only C0-continuous. Bezier Euler and Bezier SLERP use the 1/3-factor tangent construction to achieve C1 continuity, producing smoother curves that better track the shape of the input motion through the large oscillations in this segment. Bezier methods occasionally overshoot slightly at peaks and troughs, but overall follow the input more faithfully. The Euler and quaternion variants are visually nearly identical here since the lfemur X-axis is predominantly single-DOF.
 
**Graph 3 & 4 (root, Z-axis, frames 200–500):** All three curves overlap almost perfectly in both graphs. The root Z-axis rotation changes slowly and monotonically across this segment — a smooth arc from ~−25° to ~−6° — so even linear interpolation is highly accurate at N=20. This illustrates that the advantage of higher-order and quaternion methods is specific to fast-changing, high-curvature motion; for slow, nearly-linear segments all methods converge to the same result.
 

## Videos
 
All three videos use `135_06-martialArts.amc`, N=40. Input motion shown in **red**, interpolated motion in **green**, superimposed at tx=ty=tz=rx=ry=rz=0.
 
| Video | File | Method |
|---|---|---|
| Input vs. Bezier Euler | `output/be_n_40.mov` | Bezier Euler, N=40 |
| Input vs. SLERP Quaternion | `output/sq_n_40.mov` | SLERP Quaternion, N=40 |
| Input vs. Bezier SLERP Quaternion | `output/bs_n_40.mov` | Bezier SLERP Quaternion, N=40 |
 
With N=40 the keyframe spacing is large enough that differences between methods are clearly visible. Bezier methods produce noticeably smoother transitions — particularly during fast kicks and arm swings — compared to the more mechanical look of the linear methods.