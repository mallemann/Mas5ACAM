🇩🇪 [Deutsch](README.md) | 🇬🇧 **English**

# Mas5ACAM – 5-Axis CAM for X, Y, Z, A, C (Table-Table)

Windows desktop application (C# / .NET 10, WinForms) that calculates a
**simultaneous 5-axis toolpath** from a 3D model and writes a G-code program from it.
The 3D view is its own software renderer on GDI+ – **no NuGet packages,
no external dependencies**, same design as `Code Projects\GCodeViewer`.
Project page: https://masdrive.ch/myprojects/projects/mas5acam/

The user interface is in German; labels are quoted below in German with their English meaning.

![Workpiece view](doc/werkstueckansicht.png)

---

## 1. The machine

| Axis | Type | Range | Remark |
|---|---|---|---|
| X, Y, Z | linear | free | Spindle is fixed, tool axis points down in machine Z |
| A | rotary about X | **−90° … +90°** | Trunnion, carries the C table |
| C | rotary about Z | **endless** | Rotary table, carries the workpiece |

Kinematic chain: `Machine → A → C → Workpiece` (table-table).
All five axes move simultaneously.

**Program zero is the workpiece zero**: center of the C table on the
table surface, probed in the home position A = C = 0. This is exactly where you set G54 in
practice.

The parameter *Tischoberfläche über A-Achse* (table surface above A axis) tells the app how far the rotary table sits above the
A axis (25 mm on many machines). This value goes **exclusively into the
kinematics** – it describes how far the zero point swings out when A tilts. It does not
shift the output coordinates:

| Case | Table 0 mm above A | Table 25 mm above A |
|---|---|---|
| Point 10 mm above the table, A = C = 0 | Z10 | **Z10** (not Z35) |
| Zero point itself at A = 0 | X0 Y0 Z0 | X0 Y0 Z0 |
| Zero point at A = 90° | X0 Y0 Z0 | X0 **Y−25 Z−25** |

The last row is the actual purpose of the value: when tilting, the zero point moves
around the pivot, and the linear axes have to compensate.

**The A axis is shown in the 3D window** – dashed magenta, horizontal in X, offset by
the table offset below the zero point, plus the distance from the zero point to the axis with its
dimension. It is fixed to the machine and therefore does not rotate: in the **machine view** you
can see immediately during playback that the workpiece tilts about it and not about the
X axis through the zero point.

![A axis in the machine view](doc/aachse_maschine.png)

Verified over the whole tilt range: the distance of the zero point to the A axis
stays constant at 25.0000 mm, the distance to the X axis varies between 0 and 35.4 mm. So the part
rotates about the A axis.

**What is orange in the 3D window can be switched off individually.** Two things are drawn
in orange: the short lines of the tool axis (checkbox *Werkzeugachsen*, tool axes) and the
dashed rapids and linking moves between the passes (checkbox *Eilgänge*, rapids). With
a complex model with many passes, the rapids in particular lie like a net over
the whole part and hide the blue cutting path. Both checkboxes are in the
animation bar below the 3D window; the checkbox *Bahn* (path) is now called *Schnittbahn* (cutting path), because
it only refers to the blue path at the contact point.

**Rotation and zero point take effect immediately.** An entry in *Modell drehen um X/Y/Z* (rotate model about X/Y/Z) or
*Nullpunkt verschieben* (shift zero point) rotates the model right away – no button needed. So that with
large meshes not every single keystroke triggers a recalculation, a
delay of 250 ms collects the input. A half-typed number such as `-` does not reset the value
to 0, but keeps the last valid state until the number is complete.
A toolpath already calculated belongs to the old position and is discarded on rotation.

**The machine data is kept.** Axis limits, table offset, machine Z0,
axis feed rates and directions of rotation describe the machine, not the workpiece. The
button **Maschinendaten speichern** (save machine data) stores them in
`%AppData%\Mas5ACAM\maschine.cfg` – a plain text file, one line per value.
They are loaded automatically on start; **Wieder laden** (reload) brings them back after an experiment.
They are only written at the push of a button, so that an experiment with other values does not
silently overwrite the proven setting.

**Direction of rotation** – internally everything is calculated according to the right-hand rule:
A+ turns workpiece Z towards machine **−Y**, C+ turns workpiece X towards workpiece +Y.
If your machine turns an axis the other way, set *A-Drehrichtung umkehren* or
*C-Drehrichtung umkehren* (reverse A/C direction). This only reverses the sign in the G-code; the calculated
motion stays the same. **Check this setting before the first test run.**

---

## 2. Sample model

On start the app generates the predefined example:

* Cylinder ⌀10 mm, length 20 mm, along Z, clamped at X = Y = Z = A = 0
* Sphere ⌀20 mm, placed tangentially on top, **center at Z = 30**, apex at Z = 40
* the **sphere is preselected as the surface to machine** (blue), the cylinder is the
  fixture and remains untouched

A second example covers the other case: **block 120 × 80 mm with a wavy
freeform surface** on top, centered on the C axis. There too only the wavy surface is
preselected; sides and bottom are the fixture. When loaded, the path type is
set to *Parallelbahnen* (parallel passes) right away.

Both models can be exported as STL; conversely the app reads any
STL files (binary and ASCII).

![Freeform surface](doc/freiform_werkstueck.png)

---

## 3. Selecting the surface to machine

An STL knows no surfaces, only loose triangles. So that "only mill the sphere" does not depend on
auxiliary constructions such as a radius band, the app detects surfaces itself:

**Ctrl + click** in the 3D window selects the surface under the pointer.
Additionally **Shift** adds another surface, **Alt** removes one.

Behind this is a region-growing method over the edge neighborhood: starting from the clicked
triangle, it keeps walking across shared edges as long as the angle between
the facet normals stays below the **crease angle** (default 35°). At a real
edge the surface stops – exactly where the eye also sees it end.

In the example:

| Click on | Result |
|---|---|
| Sphere | 9024 triangles – the whole sphere, **not a single cylinder triangle** |
| Cylinder surface | 128 triangles – top and bottom stay outside (90° edge) |
| Cylinder surface at 120° crease angle | 256 triangles – the selection runs across the edges |
| Wavy surface of the block | 26,880 triangles – sides and bottom stay outside |

The selected surface is shown in **blue**, the rest in gray. For the path calculation
only it counts: if a sampling ray hits something else first, the surface is hidden there
and no path point is created. Without a selection the whole model counts as machinable.

**Projection center from selection:** after each selection the app fits a
**best-fit sphere** through the selected triangles (least squares). If it fits
well, center and radius are taken as the projection center – in the example
exactly `(0, 0, 30)` with r = 10.000 mm at 0.000 mm mean deviation. If it does not fit,
the centroid of the surface is set and the log points this out.

---

## 4. Where X, Y and Z are

An STL brings its own coordinate system, which rarely matches the setup. The
group *Werkstück-Koordinatensystem* (workpiece coordinate system) aligns the model:

* **Modell drehen um X / Y / Z** (rotate model about X / Y / Z, degrees) – in this order
* **Nullpunkt verschieben X / Y / Z** (shift zero point, mm) – applied afterwards
* Buttons **Null = Boden Mitte** (zero = bottom center), **Null = Modellmitte** (model center), **Null = Oberkante** (top) and
  **Null = Flächenmitte** (surface center: center of the best-fit sphere of the selected surface)

The result is the workpiece coordinate system:

* Origin (0,0,0) = workpiece zero on the table surface
* **+Z = rotation axis of the C table**, points up towards the spindle
* +X, +Y = table plane at C = 0

Because +Z is the table rotation axis, the part has to stand on this axis – the
zero point buttons therefore always set a centered point.

In the 3D window **X, Y and Z (C axis) are labeled** and the zero point is marked with `0`.
The axis length adapts to the model.

The surface selection survives every change of rotation and zero point: the
triangle order is preserved, so the selection mask remains valid.

> The **linear axes of the machine**, on the other hand, are fixed by the kinematics – the
> spindle is in machine Z, A rotates about X, C about Z. What can be set is the
> direction of rotation of A and C (section 1) and the height of the table surface above the
> A axis.

---

## 5. How the path is created

### 5.0 Which path type suits which part

| Path type | For | Has Z step-down |
|---|---|---|
| **Spirale** (spiral) | Spherical and dome-like surfaces that are radially visible from one point | no |
| **Breitenkreise** (latitude circles) | the same, but as individual rings instead of one continuous spiral | no |
| **Parallelbahnen** (parallel passes) | **Freeform surfaces on a block** – grid projected from above in Z | **yes** |

The lower machining limit **Zmin**, on the other hand, applies to all three.

The path type is selected at the top of the *Strategie* (strategy) section; the fields below are active or grayed out
depending on the choice.

### 5.0.1 Zmin: how far down is machined

**Zmin limits which part of the selected surface is machined** – measured in the
**home position**, i.e. in the workpiece coordinate system before any A/C rotation.
Only contact points with z ≥ Zmin are machined. Applies to all path types.

The classic example: sphere selected as the surface, Zmin set to the center of the sphere – then
**only the upper hemisphere** is milled. 5195 path points become 3289, and the path
ends exactly at the equator.

![Zmin and A axis](doc/zmin_aachse.png)

**It is not a limit for the tool.** On a steep flank the ball of the cutter necessarily hangs
below its contact point – at the equator of the sample sphere its lowest
point is at 27.0 mm, i.e. 3 mm below Zmin. It must be allowed to, otherwise the
equator could not be finished at all. What is limited is the *surface*, not the tool position.

**The plane is displayed**, orange and labeled, so that the value can be checked –
**immediately while typing**, not only on path calculation. Only in the workpiece view: in
the machine view the part is rotated, a horizontal Z plane would be skewed there. The
checkbox *Z-Grenzen* (Z limits) in the control bar hides it.

> **Why there is no Zmax.** An *upper* machining limit would be useless when milling from above:
> what is not to be machined at the top does not belong in the selected surface.
> The value that is really needed at this point is a different one – the
> stock top, see below. Both used to be mixed up in one field "Zmax".

### 5.0.2 Stock top and Z step-down (parallel passes only)

The **Rohteil-Oberkante** (stock top) says from which height material is present. Automatically this is the
highest point of the selected surface – then there is nothing to remove that lies above the surface.
If you enter a higher value, there is raw material there: this creates
additional roughing levels, and machining starts correspondingly higher. In the
freeform example with 6 mm of raw material, 8 levels become 11.

The **maximum Z step-down** defines how much one level steps down at most; this
determines their number. The levels are spaced evenly from the stock top downwards –
not with the last one as a remainder.

The lowest roughing level is **one step-down above the lower limit**, not on it:
a level exactly there would mill a flat floor where the surface lies lower.

**The last pass is always the free finishing pass on the surface.**

![Parameters of the parallel passes](doc/parameter_parallelbahnen.png)

**Zigzag** connects consecutive raster lines directly, as long as the jump is not
larger than two step-downs. A level that does not engage anywhere is left out by the app.

### 5.0.3 Where the stepover comes from

The lateral spacing of the passes is **calculated, not set** – from the
scallop height that remains between two passes. For a flat surface
and a ball end mill with radius R:

```
h = R − √(R² − (s/2)²)     →     s = 2·√(2·R·h − h²)
```

For R3 and h = 0.01 mm this is **0.489 mm**. On a curved surface the stepover turns out
smaller; the spiral strategy calculates there with the effective radius
`1/R_eff = 1/R_Fräser + 1/r_Fläche` (cutter radius, surface radius).

| | Based on | Example |
|---|---|---|
| **Finishing** | scallop height | 0.489 mm at R3 and h = 0.01 mm |
| **Roughing** (parallel passes only) | share of the tool diameter | 2.4 mm at 0.4 · D6 |

Both values appear **in the log** after calculation, so that they are not hidden in the
formula:

```
Bahnabstand aus Scallop 0.01 mm bei R3: 0.4895 mm auf ebener Flaeche
Bahnabstand quer: Schlichten 0.4895 mm, Schruppen 2.4 mm (0.4 x D6)
```

If you want to set the stepover for other reasons – surface finish, cycle time – check
**Bahnabstand stattdessen direkt vorgeben** (set stepover directly instead) and enter it in mm. Then the
scallop is no longer used, and the log says so too.

### 5.0.4 Why the ball is dropped

For the level cuts it is **not** enough to look at the surface point vertically below the tool
and to put the cutter on the level. The cutting ball has radius R, so
it can cut **sideways** into a rising flank even though there is still air directly below it.
This happens on every flank – in the first version this meant up to
**0.66 mm of gouging below the target surface**.

The correct condition is *distance from ball center to surface ≥ R*. The app therefore really drops the
ball: for every triangle within reach, the lowest permissible
center is calculated in closed form – separately for the three cases in which the ball comes to rest on
the triangle face, on an edge or on a vertex – and the maximum is taken over all
triangles (`BallDrop.cs`). With this the self-test measures **0.0000 mm**
of gouging below the target surface.

### 5.0.5 Tool axis: surface normal or vertical

The tool axis normally follows the surface normal – that is the 5-axis case. For
a flat freeform surface this is not always wise, though: in the freeform example the
surface is inclined at most 41°, yet the C axis turns **14 revolutions**, just because
the direction of the normal changes.

That is why there is the setting **Werkzeugachse** (tool axis):

* *Flächennormale (5 Achsen)* (surface normal, 5 axes) – A and C follow the surface
* *Senkrecht (A und C stehen)* (vertical, A and C stay put) – the tool stays vertical, A = C = 0

The app points out in the log when a flat surface turns the C axis unnecessarily often.

### 5.1 Sampling – spherical coordinate projection

From a projection center (in the example the sphere center `0,0,30`, see
section 3) the surface is sampled in direction (θ, φ): θ = 0° is the north pole,
θ = 90° the equator. The ray starts **outside** the model and runs inwards;
the first hit is the outer skin in that direction. If the triangle hit does not
belong to the selected surface, no path point is created there – this keeps the cylinder
untouched. A radius band is also available but switched off, because
the surface selection does the job more cleanly.

* **Stepover** from the desired scallop height *h*. For a convex surface,
  with `1/R_eff = 1/R_Fräser + 1/r_Fläche`: `stepover = √(8 · R_eff · h)`.
  For R3 on r10 at h = 0.01 mm this is 0.43 mm.
* **Point spacing** from the chord tolerance, limited by the maximum angle step.
* **Path type** *Spirale* (spiral, continuous from the pole downwards, one C revolution per stepover)
  or *Breitenkreise* (latitude circles, individual rings with a stepover in between).

The normal does not come from the facet but from **smoothed vertex normals**
(barycentrically interpolated, crease angle 40° preserves sharp edges). This is the
difference between 0.3° and 12° normal error near the pole – and thus between a
smooth and a jittery A/C motion.

### 5.2 Tool position

For a **ball end mill** the central relationship is

```
ball center = contact point + R · surface normal
```

The center therefore always lies on the surface offset by R – **regardless of
how the tool is tilted**. The tilt only decides reachability and
clearance, never accuracy. The tool tip written in the G-code is then
`center − R · tool axis`.

The tool axis follows the surface normal, tilted by the **lead angle** (default 12°) in
the direction of the path. The lead angle has two tasks: it keeps the cut away from the dead
center of the cutter, and it defuses the C singularity at the pole, where the
normal direction would otherwise be undefined.

### 5.3 Inverse kinematics

We are looking for the axis position that sets the tool axis desired in the workpiece,
`t = (i, j, k)`, parallel to the spindle, i.e. `R_A(A) · R_C(C) · t = (0,0,1)`:

```
C = atan2(i, j)
A = atan2(√(i² + j²), k)
```

There are always two solutions – `(A, C)` and `(−A, C + 180°)`. The one chosen is the
permissible one and, in case of a tie, the one with the shorter path. C is unwrapped continuously
and in the example runs through **57.8 revolutions**; the endless axis may do that.

### 5.4 The A limit – and what it means for this part

From `A = atan2(√(i²+j²), k)` it follows directly: a tool axis with **k < 0** (i.e.
a normal pointing downwards) requires |A| > 90° and is **not reachable** on this machine.
At the equator of the sphere the normal is horizontal, there A is exactly at
90°. Below that the axis can no longer follow the normal.

This is not a calculation error but the machine. And it is not a disaster: because the
ball center lies firmly on the offset surface, **the contact point remains exact**,
even if the axis bends off at the limit. The app therefore bends it off in a controlled way,
counts the affected points and points this out in the log and in the G-code header. In the
3D view these tool axes are **red** instead of orange.

In the example, milling thus continues down to **θ ≈ 142°**, i.e. 52° below the equator. Further
down the shank hits the end face of the cylinder – there the collision check takes over.

### 5.5 Collision

The tool is checked as a combination of capsules (exact distance segment/triangle):

* Cutting ball – may touch, but no engagement beyond the gouge tolerance
* Shank from the ball center up to the free length
* Holder above, with safety clearance

Violating points are discarded; the path ends there or is interrupted and
re-entered.

> **Not checked** are table, clamps, trunnion and machine enclosure. The model
> only knows workpiece and tool.

---

## 6. The G-code

The output is **finished machine coordinates**: the kinematics are calculated in the CAM,
the control needs **no RTCP / TCPM / M128**. This means the program runs on
LinuxCNC, Mach, Fanuc, Haas – anywhere A and C are known as normal axes.

```
%
O1001 (5ACAM)
(... Kopf mit Maschine, Werkzeug, Strategie, Achsbereichen, Hinweisen ...)
(Satzaufbau: N | G | X Y Z [mm] | A C [Grad] | F - alle Achsen in jedem Satz)
(--------------------------------------------------------------------)
N10     G21 G90 G94 G17 G40 G49 G80
(Start im Maschinenraum, unabhaengig vom Werkstuecknullpunkt)
N20     G53 G0 Z-1.000
N30     T1 M6
N40     S12000 M3
N50     M8
N60     G0 A0.000 C0.000
N70     G93
(Schnitt ab Theta 0.0 Grad, 5195 Punkte)
N80     G0                     Z120.000  A0.000   C0.000
N90     G0                     Z120.000  A12.000  C86.000
N100    G0 X0.000    Y-8.940   Z120.000  A12.000  C86.000
N110    G0 X0.000    Y-8.940   Z42.060   A12.000  C86.000
N120    G1 X0.000    Y-8.940   Z39.060   A12.000  C86.000      F100.000
...
N52080  G0 X2.615    Y-19.738  Z120.000  A90.000  C-20705.134
N52090  G94
N52100  M9
N52110  M5
(Ende im Maschinenraum)
N52120  G53 G0 Z-1.000
N52130  G0 A0.000 C0.000
N52140  M30
%
```

(The comments in the G-code are written in German by the app.)

### Start and end in machine coordinates

The program starts and ends with **`G53 G0 Z-1`**. G53 moves in
machine coordinates for that block, i.e. independently of any zero point – so the run always starts and ends
at the same safe height, even if a different workpiece zero was set last time.
At the start the block comes **before the tool change** (move up first, then
change), at the end **after M5 and before M30**.

After that the Z position in the workpiece system is unknown. The post processor therefore clears its
modal memory and writes the Z value explicitly again in the next block – otherwise
there would be a block without Z, and the control would stay at machine height.

**The C axis is not wound back.** At the end of a run it stands at several
thousand degrees – in the sphere example −20705°. Moving to `C0` would mean turning the part 57 times about
its own axis without any benefit: every full revolution leads to the same
position. The **nearest multiple of 360°** is therefore approached instead:

```
(C auf -20880 Grad = -58 volle Umdrehungen: dieselbe Stellung wie C0, nur 174.9 Grad Weg statt 20705.1)
N52130  G0                               A0.000   C-20880.000
```

Same orientation as C0, but at most 180° of travel.

Both can be switched off in the *Postprozessor* (post processor) section, or set to a value other than
−1.

### Block layout – every line readable on its own

Two switches in the *Postprozessor* section control readability, both are
switched on by default:

* **Vollständige Sätze** (complete blocks) – every line contains G, X, Y, Z, A, C and F, even if a
  value has not changed. Every block shows where the machine is, without
  searching backwards for when X was last written. Switched off, the post processor works
  modally (only changed words) – shorter file, but no longer self-explanatory
  line by line.
* **Spalten ausrichten** (align columns) – the axis words are placed in fixed column widths below each other,
  including the block number, so that the columns do not shift from `N10` to `N52130`.
  Padding is always added **after** the number, never between address letter and number –
  every control can handle that.

Written out in full, the sample file grows from about 265 KB to 400 KB. For controls
with limited program memory both can be switched off.

### Feed rate – why G93 is the default

The part sits rotationally symmetric on the C axis. During milling the
**linear axes therefore hardly move** – the cutting motion comes almost entirely from the
C rotation. In the example this applies to 5120 of 5195 blocks. An F value in mm/min
does not describe such a motion; **G93 inverse time** (`F = 1 / block time in
minutes`) describes it exactly and without the control knowing the kinematics.

If you cannot use G93, choose *G94 mm/min, kompensiert* (compensated): there F is
scaled per block so that the target feed rate arrives at the workpiece. The app warns in the log when
the linear axes dominate and G94 is therefore not very meaningful.

In both cases the block time is additionally limited by the **maximum axis feed rate of the
rotary axes** (default A 3600, C 7200 degrees/min). Without this brake the rotary axes
would run unrealistically fast near the pole, because there the path at the workpiece is almost zero but the
C rotation is large.

### Approach and retract

Because the tool axis in machine space is always machine Z, lifting along the
tool axis is simply **Z+**. Order per cut: to the retract plane, then rotate A/C,
then position X/Y, then rapid down to the clearance height, then plunge at feed rate.

---

## 7. The user interface

On the left the parameters (model, workpiece coordinate system, surface to machine,
tool, machine, strategy, collision, technology, post processor) with the
log below, on the right the 3D preview.

**Switching the view:** below the 3D window, in the line with the playback buttons –
`Ansicht: ( ) Werkstueck ( ) Maschine` (view: workpiece / machine). Which one is currently active is also shown at the top left
of the 3D window.

The two views:

* **Workpiece view** – the part stands still, the tool tilts. The CAM view.
* **Machine view** – the tool stands vertical, the part rotates with A and C,
  exactly as the machine does. **This is the actual G-code check.**

![Machine view](doc/maschinenansicht.png)

The slider and Start/Pause play back **the whole program** block by block – rapids,
approach, cut, retract and the two G53 retracts, in exactly the order in which
they appear in the G-code. The list is created while writing the G-code, from the same source;
animation and program therefore cannot diverge. Linking moves are drawn
**dashed orange**, the cutting path cyan.

At the end the tool is retracted, A and C at 0 – just as the program ends:

![End of program](doc/programmende.png)

The app only knows where `G53 Z-1` lies in the workpiece coordinate system if
**Maschinen-Z0 über Nullpunkt** (machine Z0 above zero point) is entered in the *Maschine* (machine) section. Without this value the
animation shows the retract plane instead and adds "Höhe im Werkstücksystem unbekannt" (height in workpiece system unknown).
The value has no influence on the generated G-code.

At the top left, block number, motion type, X/Y/Z, A/C, contact point and F value are shown continuously.

**Entering Zmin:** check *Nach unten begrenzen (Zmin)* (limit downwards) in the *Strategie* section –
then the field below becomes editable, prefilled with the lowest point of the selected
surface. **Stock top** likewise: uncheck *Rohteil-Oberkante = höchster
Flächenpunkt* (stock top = highest surface point). Both checkboxes can always be operated, regardless of the path type.

**All inputs take effect immediately in the preview** – Zmin plane, stock top and the
position of the A axis follow while typing, without recalculation. An incomplete input
(empty field, a lone minus) leaves the previous value in place.

Mouse: left drag = rotate, right drag = pan, wheel = zoom,
**Ctrl+click = select surface** (+Shift = add, +Alt = remove). The surface selection
works in both views – in the machine view the view ray is rotated back
through A and C for this.

---

## 8. Build and run

```
dotnet build "Code Projects\5ACAM\Mas5ACAM.sln" -c Release
```

Result: `src\bin\Release\net10.0-windows\Mas5ACAM.exe`.
Requirement: .NET 10 Desktop Runtime. Alternatively open `Mas5ACAM.sln` in Visual Studio.

Optional start parameters:

```
Mas5ACAM.exe teil.stl                 STL beim Start laden
Mas5ACAM.exe --shot bild.png [stl]    Diagnose: rechnen, zwei PNG ablegen, beenden
```

(`teil.stl`: load an STL on start; `--shot`: diagnostics – calculate, save two PNGs, exit.)

---

## 9. Self-test

The calculation core can be tested without the user interface:

```
dotnet run --project "Code Projects\5ACAM\selftest\Selftest.csproj" -c Release -- C:\Temp
```

Among other things, the following is checked:

| Check | Result |
|---|---|
| `Forward()` sets the tool axis exactly in machine Z | error < 1e-15 |
| `ToolAxisFromAC` is the exact inverse of `SolveAC` | error < 1e-15 |
| `Inverse(Forward(p)) = p` (with table offset) | error < 1e-13 |
| Axis with k < 0 is detected as unreachable, A limited to 90° | yes |
| Cutter center everywhere 13 mm from the sphere center | max. 0.011 mm |
| Output machine position is the tool tip | exact |
| A stays within −90 … +90° | yes |
| **Surface deviation with linear block interpolation of all five axes** | **max. 0.011 mm** |
| Blocks with simultaneous linear and dual rotary axis motion | > 3200 |
| C runs through more than one revolution | 57.8 revolutions |
| Click on the sphere selects exactly the sphere, no cylinder triangle | 9024 of 9280 |
| Click on the cylinder surface stops at the 90° edges | 128 triangles |
| Best-fit sphere of the selection | (0,0,30), r = 10.0000 mm, residual 0.00000 mm |
| Surface selection survives rotation and zero point shift | yes |
| **Path in a tilted coordinate system** | cutter center max. 0.011 mm off |
| Freeform: click selects exactly the wavy surface | 26,880 of 27,826 |
| Freeform: largest Z step-down stays below the limit | 2.686 mm at 3 mm limit |
| **Freeform: gouging below the target surface** | **0.0000 mm** (4460 points checked) |
| Freeform: finishing pass lies on the surface | 0.0000 mm deviation from R |
| **Sphere with Zmin at sphere center: only the upper half** | 3289 instead of 5195 points, theta ends at 90° |
| No contact point below Zmin | lowest 30.0033 mm at Zmin = 30 |
| The cutter ball may hang below Zmin | lowest ball point 27.0 mm |
| Stock top above the model creates additional roughing levels | 11 instead of 8 |
| The finishing pass is kept in both modes | 0 level points in the last pass |
| Input takes effect immediately in the preview, without recalculation | Zmin 33.5 and A axis −25 visible immediately |
| Tool axis vertical: A and C stand still | 0.000° motion |
| Click round trip pixel → triangle | 0.000 mm, in both views |
| **Exactly two G53 blocks**, before the tool change and after M5 | yes |
| The first motion block after G53 writes Z explicitly | yes |
| **Animation contains all blocks**, not just the cuts | 5205 blocks for 5195 cutting points |
| Last block sets A and C to 0, preceded by the G53 retract | yes |
| With machine Z0 = 400 the retract is at Z 399 | exact |
| **C ends on a multiple of 360°** – same position as C0 | −20880° = −58 revolutions |
| For this C only turns 174.9° instead of 20705.1° | yes |
| Machine data survives save → change → load | yes |
| Input `90` in the rotation field tilts the model **without a button** | 40 mm high → 20 mm high |
| Half input `-` leaves the rotation at 90° | no fallback to 0 |
| Toolpath is discarded on rotation | yes |
| Checkbox *Eilgänge* (rapids) off: image changes | 9204 pixels |
| while the blue cutting path stays | 1233 → 1227 pixels |

The most meaningful row of the table is the surface deviation with linear interpolation: there the block midpoint is
recalculated the way the control really moves to it with linear interpolation of all five axes,
and measured against the target surface. The 0.011 mm are the
facet error of the STL model itself – so the path is as accurate as the model
allows.

Two diagnostic switches via environment variables: `NDIAG=1` compares the interpolated
normals with the analytical sphere normal, `DUMP=1` outputs an excerpt of the
path points with tangent, axis and axis position.

---

## 10. Limitations

Honestly, what the app **cannot** do:

* **Ball end mills only.** No torus, flat end or disc cutters.
* **Roughing only in Z levels** and only with the parallel passes. There is no
  rest material tracking: every level runs over the whole surface, even where a higher
  level has already removed everything. This is safe, but not the shortest path.
* **No stock model.** The stock top is a number, not geometry – laterally
  the rectangle above the selected surface is always machined.
* **Surface selection via the crease angle.** If one surface merges tangentially into the next,
  both run together; then only a smaller crease angle or several
  clicks with Shift and Alt help.
* **One strategy:** spherical coordinate projection from a center point. It suits
  everything that is radially visible from that point – spheres, domes,
  turbine-blade-like shapes. For a prismatic shape it is the wrong tool.
* **Collision check only tool against workpiece.** Table, clamps and machine enclosure
  are not modeled.
* **No axis acceleration, no look-ahead.** The time estimate is a pure
  path-divided-by-feed calculation with rotary axis limit.
* **Accuracy is limited by the STL.** A coarsely faceted model yields a
  coarsely faceted surface; the path calculation itself works in the 1e-14 range.
* The program has **not been proven on a real machine**. Before the first run:
  check directions of rotation, check the retract plane, test in single block and without a workpiece.

---

## 11. Code structure

| File | Contents |
|---|---|
| `Geometry.cs` | Vector and angle math |
| `Mesh.cs` | Triangle mesh, smoothed vertex normals, distance segment/triangle |
| `MeshTopology.cs` | Edge neighborhood, surface selection, best-fit sphere |
| `Workpiece.cs` | Workpiece coordinate system: rotate model and set zero point |
| `TriGrid.cs` | Voxel grid for ray casting (DDA) and box query |
| `StlIo.cs` | Read (binary/ASCII) and write STL |
| `ModelGenerator.cs` | Sample model sphere on cylinder |
| `Kinematics.cs` | Table-table kinematics AC, forward, inverse, solution choice |
| `MachineSettings.cs` | Machine data in `%AppData%\Mas5ACAM\maschine.cfg` |
| `CamParameters.cs` | Tool, machine, strategy, technology, post processor |
| `Toolpath.cs` | Path points, cuts, key figures |
| `ToolpathGenerator.cs` | Sampling, tool position, kinematics, feed rate |
| `ToolpathRaster.cs` | Parallel passes, level roughing, thinning by tolerance |
| `BallDrop.cs` | Dropping the ball – lowest gouge-free center |
| `ToolCollision.cs` | Tool/holder against model |
| `PostProcessor.cs` | G-code output, modal, G93/G94 |
| `Viewport3D.cs` | Software renderer on GDI+ |
| `MainForm.cs` | User interface |
| `selftest/` | Tests of the calculation core without user interface |

The folder `doc\` also contains a finished sample program
(`beispiel_kugel_5achs.nc`, G93, complete blocks) and the sample model as STL.

## 12. License

[MIT](LICENSE.txt) – Copyright (c) 2026 Martin Allemann
