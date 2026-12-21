# cookieCutter

Offline browser tool for converting closed black-on-white line art into a matching cookie cutter and embossing stamp. Open `cookieCutter.html` locally, load an image or the built-in synthetic example, adjust dimensions, generate and export binary STL files in mm.

Initial implementation uses a dependency-free raster height-field mesh, with a configurable grid pitch, rather than smooth vector polygons. Closed outer contours are required. Inspect the mask and STL in your slicer before printing. Portraits stay local. No claim of food-contact certification.

## v0.2

Generate creates lightweight preview meshes on a grid of at most 95 cells along the largest dimension; full-resolution stamp and cutter geometry is generated only when exporting. The third export, `handle.stl`, is an ergonomic revolved handle with a blind socket matching the 6 mm tall circular boss on the rear of the stamp. Default boss diameter 18 mm, radial clearance 0.25 mm, handle height 55 mm. The mount position is selected near the centroid subject to a 2 mm backing margin. Dry-fit before use; a friction fit depends on printer tolerances. The flat socket ceiling may require bridging/support; orient parts in the slicer as appropriate. Preview remains approximate; full-resolution export may still take time.

## v0.3 — flat-backed stamp

The v0.2 boss/socket connection is reversed. The stamp now has a flat rear plane with a 2.6 mm deep blind recess and a default 5 mm backing (minimum 4 mm). The handle carries a 2.2 mm tall chamfered peg, default diameter 18 mm, fitting a nominal 18.5 mm recess. Print the stamp rear down; the recess ceiling still needs bridging across the socket or suitable support. The handle can be printed grip-end down with a brim if needed. The connection is a locating slip fit, not a guaranteed friction lock; verify printer tolerances. The old v0.2 handle is incompatible.

## v0.4 — simplified studio and GPU preview

Basic tab exposes overall height and pattern depth. Advanced tab retains all previous controls. The main viewport uses native WebGL with an orthographic camera, depth buffer, directional lighting, cached GPU vertex buffers, orbit, zoom, Shift-drag pan, top/bottom and reset views. A reduced-resolution Canvas fallback is available if WebGL initialization fails. GPU preview uses a grid up to 220 cells along the largest dimension, independent of full-resolution STL export. No CDN or installed plugin is required. JavaScript syntax and element IDs were checked; live browser rendering and performance have not yet been benchmarked.

## v0.5 — high-resolution preview and compact handle

WebGL preview now uses the original grid whenever its longest side is at most 600 cells, versus 220 previously. Larger grids are downsampled by an integer factor. Preview meshes are created only for the selected part and released when switching parts; the Canvas fallback stays at 95 cells. STL resolution is unchanged.

The reusable handle is now a low-profile grip with a flat broad printing base and narrowed finger grip. Default total height is 24 mm (adjustable 16–60 mm), maximum diameter 30 mm with the default 18 mm peg. Export is already oriented with the grip on the build plate and peg pointing up. The mating peg is unchanged: 18 mm nominal diameter, 2.2 mm length. Existing v0.3/v0.4 stamps remain compatible. Actual print duration depends on slicer settings.

## v0.6 — reinforced cutter

Default cutter wall is 1.8 mm, cutting tip 0.8 mm, rim width 5 mm, rim height 3 mm and tip taper height 4 mm. The tip is supported by a progressively widening raster profile instead of the former 2 mm tall constant-width thin edge. The inner cutting contour and stamp clearance are unchanged. Advanced settings expose the new rim and taper heights. The outer rim has a shallow supporting slope, with a shoulder at the main wall. Print rim-down. Check slicer perimeter continuity, particularly at tight concave corners; physical strength and print adhesion are not yet tested.

## v0.7 — adaptive pattern relief and contour smoothing

Default maximum pattern depth is 4.5 mm. Adaptive depth is enabled by default, with minimum detail depth 1.5 mm and full-depth stroke width 2.5 mm. The distance transform and inscribed disk propagation estimate local width without deleting foreground pixels. Pattern contour smoothing is enabled by default and moves shared mesh vertices in XY by a bounded fraction of the grid pitch; it affects both preview and exported STL. Both switches and depth parameters are in Advanced. This is conservative raster smoothing, not true vector extrusion. The relief is quantized in height and narrow features may still be below printer resolution. Shallower features only engage after the taller ones penetrate sufficiently. Synthetic tests passed; actual portrait printing and dough transfer remain untested.

## v0.8 — continuous relief roof

Uniform 4.5 mm pattern depth is the default again; adaptive detail depth is optional and disabled by default. Adaptive depth is no longer quantized. Adjacent foreground cells share interpolated corner heights on the triangulated roof instead of vertical walls between different relief heights. Boundary smoothing remains enabled, but the outer backing boundary is protected. Existing cutter and handle geometry are unchanged. Synthetic mesh tests passed for uniform and adaptive relief; true vector contours and actual portrait/slicer validation remain open.

## v0.9 — contour smoothing and conservative draft

Explicit boundary adjacency is smoothed in four bounded passes. A new Advanced setting requests a draft angle (default 4 degrees, range 0–8). The stamp contact surface retains its smoothed XY footprint; ridge feet expand outward within a conservative grid displacement budget. Uniform 4.5 mm relief remains default. The draft is limited by the raster triangulation: actual angle can be much smaller than requested, especially at fine grid pitch. This is not a full vector polygon remesh. Cutter and handle unchanged. Synthetic mesh tests passed for 0, 4 and 8 degrees; actual portrait and print validation remain open.

## v1.0 — vector stamp geometry

Vector stamp geometry is enabled by default. Marching squares traces subpixel contour crossings from a finer grayscale sampling grid (up to 3× the original grid resolution, capped at four million samples). Two conservative corner-rounding passes are optional via Smooth pattern contours. Polygon caps with holes are triangulated using bundled Earcut 2.2.4 (ISC license included in HTML); walls are extruded directly from contour polygons instead of square pixel columns. The stamp backing and circular rear socket are also meshed as polygons. Preview and export share the same vector mesh. Uniform 4.5 mm relief is retained. Vector mode uses vertical walls: legacy adaptive height and draft require disabling Vector stamp geometry. The cutter remains raster-based and the handle is unchanged. Every vector stamp is checked for oriented edge incidence and positive volume after float32 conversion. If smoothing fails, unsmoothed vector contours are retried; errors are reported rather than silently exporting a failing vector mesh. Tests on synthetic rings, narrow diagonal strokes, closely spaced features and intersecting curves passed. Actual portrait and slicer validation remain outstanding.

## v1.1 — vector cutter

Vector cutter geometry is enabled by default (Advanced). The inner contour, cutting tip, main wall and pressing rim use interpolated distance-field contours with optional rounding. The sloped tip and rim surfaces are triangulated annuli, without the previous quantized height terraces. The existing dimensions and nominal stamp clearance are retained. The same audited vector mesh is used for preview and export. Raster cutter mode remains available. Synthetic circular, curved concave and angular concave silhouettes passed oriented edge and positive volume tests. Actual portrait fit and print testing remain outstanding.

## v1.2 — tighter handle fit

Vector stamp socket fit allowance defaults to +0.05 mm radially (18.10 mm socket for the 18.00 mm peg), previously +0.25 mm. Advanced allows -0.15 to +0.8 mm in 0.025 mm steps; negative values produce nominal interference. The peg has a tapered lead-in and a short full-diameter seating section. Actual fit depends on printer tolerances; measure or test before forcing the joint. Legacy raster stamp mode still requires its original minimum clearance based on grid pitch. For an already printed old 18.5 mm nominal socket, regenerate only the handle with a larger peg diameter, chosen according to measured socket size. No physical fit test has been performed.

## v1.3 — centre-rise compensation

Optional Basic-tab toggle **Compensate centre rise** creates a convex spherical-cap stamping face, default centre compensation 1.5 mm when enabled (0.25–4 mm). The front backing surface and portrait ridges rise together, preserving their local vertical relief; the rear and recessed handle socket remain unchanged. The cap centre is the XY bounding-box centre and its radius is defined by the farthest outline point, where compensation is zero. The same curved vector mesh is used for preview and STL export. Requires vector stamp mode. Cutter and handle unchanged. This is a geometric compensation experiment, not a guarantee of flatter baked cookies. Test compensation against actual dough thickness and measured baking rise.

## v1.4 — stronger centre compensation

Centre compensation now uses an elliptically scaled spherical-cap profile based on the two XY bounding-box half extents, rather than a circular reference based on the farthest outline vertex. The requested sag is reached at the bounding-box centre and falls to zero on and beyond the reference ellipse (not necessarily every point of an irregular outline). Default when enabled is 3 mm; range 0.25–6 mm. Curved stamp exports include the compensation in the filename and the status displays measured total mesh height. The rear and socket remain unchanged. Actual baking performance is untested.

## v1.5 — negative spherical cut

The optional Basic-tab Concave pattern cut replaces convex compensation. It subtracts a spherical-cap profile from the relief only; the flat backing and socket remain unchanged. The cut is deepest at the bounding-box centre and zero at and beyond a circle of radius equal to the shorter XY half extent. Default cut 1.5 mm, adjustable 0.25–4.25 mm, subject to retaining at least 0.25 mm of relief. With default 4.5 mm relief the centre retains 3 mm. Export filename includes `concave` and cut depth. Actual dough transfer remains to be tested.

## v1.6 — convex spherical pattern trim

Replaces the v1.5 concave cut. The optional Basic-tab **Convex pattern trim** removes material only from the raised pattern, preserving the original centre height and progressively shortening outer ridges. The reference circle is centred on the XY bounding box and reaches the farthest footprint vertex. Outer trim defaults to 1.5 mm and is limited to leave at least 0.25 mm of relief. Both backing faces and the socket remain unchanged. The profile is a shallow spherical cap, not a literal hemisphere. Export filenames include `convex-trim` and trim depth. Synthetic topology and height checks passed; physical print and baking tests remain outstanding.
