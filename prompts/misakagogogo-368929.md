# Opus 5.6 video by @misakagogogo

[Original post](https://x.com/misakagogogo/status/2135339650055368929)

- **Author:** [@misakagogogo](https://x.com/misakagogogo)
- **Followers:** 628
- **Posted:** 2026-12-22 19:40 (北京时间)
- **Metrics:** 52 views · 3 likes · 1 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The HELIOS-X hexapod, spiral chuck, Chinese interface, graphs and parameter values are visible in the frames; the one-shot claim and 6DOF description come from the post. The kinematics method and web stack are inferred.

## 反推 prompt

~~~text
Build HELIOS-X, a fully parametric, interactive 6-degree-of-freedom Stewart platform with a self-centering chuck on top, as a browser application that feels like professional CAD and animation software. Interface in Simplified Chinese. All geometry generated from parameters in code, no imported models.

Mechanism, with real engineering detail:
- Fixed triangular base plate with truss-shaped cut-outs, bolts and brackets.
- Six electric actuators in three pairs. Each has a universal joint, housing and guide, servo motor, planetary gearbox, ball screw, extending rod and ball joint, and every internal part exists and moves.
- White triangular moving platform with a central opening.
- Planar spiral-scroll chuck: a brass-colored scroll disc turns and drives three stepped steel jaws in and out together to grip a cylinder.

Behavior: solve inverse kinematics for all six legs from X, Y, Z, roll, pitch and yaw. The screw rotation, rod length and joint angles must follow from the same solution. Include limits for stroke, joint angle and collisions.

Interface: dark grey, dense, Blender-like.
- Menu bar 文件 / 编辑 / 视图 / 仿真 / 帮助, workspace tabs 装配, 运动, 动力, 空间, 验证, 演示.
- Center: 3D viewport with grid, axis gizmo, tools and an info label with the current frame.
- Upper right: collapsible part tree for every actuator (万向节, 伺服电机, 行星减速器, 滚珠丝杠, 伸缩杆).
- Lower right: live parameters such as fixed joint radius 560 mm, moving joint radius 276 mm, angle offset 60°, initial height 620 mm, base thickness 32 mm. Editing any value rebuilds the model immediately. A 诊断 section lists interference and tolerance warnings.
- Bottom: curves of extension speed for the six actuators in six colors, and a 90-second timeline with named stages from idle, lift and compound motion to transmission, clamping, payload and reset.
- Status bar with minimum clearance, total mass, fps and triangle count.

Rendering: neutral charcoal studio, anodised dark metal, brushed steel, white enamel, brass, with orange only for highlights and selection. Support x-ray, section cut and exploded view.

Presentation film from the 演示 workspace, with only large thin numerals over the model:
1. The upper actuator housings dissolve into wireframe while the lower halves stay solid with orange cut edges, showing the screws inside; Z height counts up.
2. Chuck close-up with a ghosted workpiece: scroll turns, jaw position and grip force update.
3. Top view of the platform rotating over its base, the joint hexagon outlined in orange, six bars for leg lengths L1-L6 in mm.
4. Pull back to reveal the complete software with everything running live.
Smooth, slow camera with no cuts during mechanical motion. All displayed values must come from the solver.
~~~
