# Geometry baseline

The input is cropped to the dark bounding box, scaled to the requested physical height minus twice the margin, and thresholded on a padded grid. Exterior background is flood-filled with 4-connectivity. The complement yields the filled silhouette. An exact separable squared Euclidean distance transform provides outward offsets. Stamp backing ends at margin minus clearance; dark pixels rise above the backing. The cutter consists of three stepped concentric bands: cutting edge, supporting wall and pressing rim. Both models use a shared mirrored coordinate system.

STL uses a height-field surface with cell top and bottom faces and exposed vertical faces. Vertical walls are split at common height levels. A simple adjacent-column test checks edge incidence, but diagonal-only contact can still cause non-manifold edges. Full topology validation and repair, smooth vector contours, a continuous taper, minimum line-width processing and browser performance testing remain open. The built-in synthetic example avoids distributing private portraits.

## v0.2 handle and performance

Stamp boss is joined at z=0 by deleting coincident internal faces, and extends toward negative z, opposite the embossing pattern. A matching separate revolved handle has a 6.6 mm deep blind cylindrical socket. The boss is rasterized; radial clearance must exceed half a grid diagonal. Handle surface uses 96 angular segments. Coarse preview is max-pooled and generated separately from export geometry; pointer events are coalesced with requestAnimationFrame. Syntax and synthetic mesh edge-incidence, winding and signed-volume checks passed for adjacent columns, a rectangular stamp with boss and handle. Actual browser performance and physical fit are not yet measured. Diagonal grid contacts remain a possible non-manifold case.

## v0.3 reversed joint

The stamp no longer extends below z=0. Subtract the recessed socket by removing the contacting bottom faces and inserting reversed cavity wall and ceiling triangles. Peg diameter is configured on the handle; cavity diameter is peg diameter plus twice radial clearance. Depth 2.6 mm, peg length 2.2 mm. Synthetic stamp and handle tests passed oriented edge incidence and positive volume checks. Bridging and actual physical fit remain untested.

## v0.4 viewer

The preview renderer uses native WebGL, uploads interleaved position/normal data only when switching mesh, and updates camera uniforms during interaction. The preview grid is capped at 220 cells along the largest dimension with WebGL and 95 with Canvas fallback. Preview is approximate; export uses the original full-resolution geometry. Geometry and handle interface remain unchanged.

## v0.5

The compact handle uses the same revolved 96-segment mesh and peg geometry, with a shorter grip profile. Rotate 180 degrees about X to export grip-down and peg-up while preserving outward normals. Synthetic edge-incidence, winding and signed-volume checks passed for heights 16, 24 and 60 mm. At default diameter and height, the new solid-envelope volume is 12.27 cm³ versus 32.66 cm³ for the previous 55 mm handle (about 62% smaller). This is not a slicer filament or duration estimate. Preview cap increased to 600 cells for WebGL; only the selected model is meshed and cached. Live browser memory and performance at the increased resolution remain to be tested.

## v0.6 cutter profile

The cutter height field is a monotonic function of outward distance from the unchanged inner cut contour. The first 0.8 mm reaches 15 mm, then the outer surface tapers to approximately 11 mm at 1.8 mm wall width. Outside the main wall the rim slopes from about 5 mm to 3 mm at 5 mm width. Heights are quantized at 0.4 mm (raster approximation, not a smooth CAD bevel). The tip must span at least two grid cells. A synthetic square-ring test passed oriented edge-incidence and positive-volume checks. This is not validation of all arbitrary contours or physical print strength.

## v0.7 adaptive relief

For each foreground cell, estimate inscribed disk radius from the distance to background (minus half a cell), then propagate the maximum covering disk radius to its foreground neighbors, capped at half the full-depth width. Map local width to depth using a smoothstep between 0.6 mm and the configured full-depth width; quantize to 0.25 mm, clamped to minimum and maximum. All foreground cells are retained. For pattern contour smoothing, degree-two boundary grid vertices move 0.32 times the sum of the two neighboring edge direction vectors (in grid units). Apply identical XY displacement to every corresponding vertex at or above the backing height, so shared boundaries stay coincident. The backing and cutter remain raster-based. A synthetic narrow and wide stroke test retained all 300 foreground cells, produced depths 1.5 and 4.5 mm respectively, and passed oriented edge incidence. This is not a comprehensive topology or printability guarantee.

## v0.8 continuous roof

Use reliefMesh for the stamp upper and backing surface: each foreground corner receives the mean height of incident foreground cells. Emit sloped roof triangles, and vertical relief walls only at foreground/background boundaries. The backing top remains planar outside the relief; the recessed mounting socket is unchanged. No 0.25 mm depth quantization or internal vertical terraces. Smoothing skips vertices touching the exterior backing boundary. Synthetic varying-width stroke and uniform roof tests passed oriented edge incidence and positive volume. Diagonal-only contacts remain a possible non-manifold case. XY geometry is still raster-derived; no guarantee of actual printability or dough transfer.

## v0.9 contour adjacency and draft

Boundary vertices are explicitly connected along foreground/background grid edges. Degree-two vertices away from the backing boundary undergo four averaging iterations, each constrained to +/-0.35 grid cell relative to the original location. The outward normal is estimated from incident foreground cells. At backing height only, request depth*tan(angle) expansion, capped to 0.35 grid cell and total displacement +/-0.4 grid cell per axis. The cap preserves the underlying triangulation and prevents adjacent raster gaps from closing, but means that the requested draft is an upper target, not guaranteed actual angle. For 0.2 mm pitch and 4.5 mm relief the nominal additional displacement cap is 0.07 mm (~0.9 degrees on a straight wall). True vector contour extrusion with robust polygon offset/triangulation is still outstanding. Synthetic narrow and varying-width strokes passed oriented edge incidence and positive volume tests. Diagonal-only contacts remain a possible non-manifold case.

## v1.0 vector stamp

Trace scalar-field zero crossings with marching squares; split ambiguous diagonal foreground contacts. The stamp pattern uses a separately resampled antialiased grayscale canvas, up to 3× the base grid (four-million-sample budget). At 0.2 mm grid pitch and sufficient budget the contour sampling pitch is about 0.067 mm. The backing polygon is extracted from the original support mask. Closed contour loops are optionally rounded twice using 20% corner cutting and exact collinear points are removed. Nest rings by containment parity; triangulate polygon caps and holes with Earcut 2.2.4, bundled under its ISC license. Extrude contour walls directly; bottom socket is a 96-segment circle. Collinear cap-edge subdivision matches cap and wall edge incidence, using a tight numerical tolerance. Cache the same float32-coordinate geometry for preview and export. Verify positive signed volume and exactly two oppositely directed faces at each quantized edge. These are edge/winding checks, not a comprehensive self-intersection or vertex-manifold proof. Synthetic curved/narrow/close feature tests produced 18,002, 18,040 and 20,632 triangles with no failing edges after float32 conversion. No actual portrait browser or physical print test yet. Vector mode intentionally uses uniform relief with vertical walls; legacy raster mode retains prior adaptive and draft settings. Cutter vectorization is not implemented.

## v1.1 cutter vectorization

Extract nested distance-field isolines at margin, margin+edge, margin+wall and margin+rim. Use polygon walls and planar annular caps, and lift triangulated annuli to the heights of the tip taper and rim transition. The inner wall remains vertical; the outer taper is a continuous piecewise-linear surface. The original raster silhouette supplies the distance field, so the contour is still an approximation at the configured grid pitch, not an exact analytic offset. Verify contour nesting, float32 oriented edge incidence and positive volume. Retry without contour rounding if the initial mesh fails. Raster mode is available when vector contour generation fails. Synthetic circle, three-lobed curve and concave angular tests yielded 21,740, 26,944 and 11,088 triangles respectively, with zero failing edges. Physical fit, self-intersections and printability across arbitrary inputs are not comprehensively validated.

## v1.2 mounting fit

The circular vector socket is not subject to the raster half-diagonal clearance constraint. Default radial fit allowance changes from 0.25 to 0.05 mm, so nominal diametral clearance falls from 0.5 to 0.1 mm. Negative radial allowance is permitted only with vector stamp mode. Peg height remains 2.2 mm and nominal seating diameter remains 18 mm; lead-in radius is 0.25 mm smaller at the tip, tapering to full radius at 1.9 mm. Synthetic handle mesh passed oriented edge incidence and positive volume tests. Friction force and dimensional accuracy are printer-dependent and untested.

## v1.3 spherical compensation

After vector stamp triangulation, subdivide long XY triangle edges by midpoint bisection and apply a spherical cap displacement with sagitta s and footprint radius r, sphere radius R=(r²+s²)/(2s). Displacement is sqrt(R²-d²)-(R-s) at distance d from the bounding-box centre (evaluated in a numerically stable equivalent form). Vertices at or below socket depth 2.6 mm remain unchanged; displacement ramps to full strength at backing height and is identical for backing-front and relief vertices at the same XY position. No changes to the cutter or mounting interface. Synthetic curved stamps at s=0.25, 1.5 and 4 mm passed float32 oriented edge-incidence and positive-volume tests; each had 47,954 triangles. Actual baking performance and browser rendering remain untested. Subdivision can increase file size.

## v1.4 compensation review

Use r=min(rx,ry), where rx and ry are the XY bounding-box half extents. Evaluate the existing spherical cap with d=r*min(1,hypot((x-cx)/rx,(y-cy)/ry)). This is an elliptically scaled spherical profile, not a literal sphere in physical XY. It provides the full nominal centre-to-reference-ellipse displacement along both axes. On a synthetic elongated stamp with a centre-crossing relief, backing 5 mm and pattern 4.5 mm, measured maximum mesh Z was 9.5, 11.0, 12.5 and 15.5 mm at sag 0, 1.5, 3 and 6 mm respectively; zero failing oriented mesh edges for each. Actual maximum depends on whether a raised feature occupies the centre. Browser/slicer and baking tests remain outstanding.

## v1.5 concave relief

Replace positive displacement of the entire front with negative spherical-cap displacement multiplied by clamp((z-base)/relief,0,1). Circular reference radius is min(rx,ry), not the earlier ellipse. All original backing and socket heights remain unchanged. This produces the equivalent clipped relief roof without a general mesh Boolean. Synthetic elongated centre-crossing relief tests at sag 0.25, 1.5, 3 and 4.25 mm had zero failing oriented mesh edges, positive volumes and centre roof heights approximately 9.25, 8, 6.5 and 5.25 mm (base 5 mm). Total maximum height remained 9.5 mm. Physical printability and baking performance remain untested.

## v1.6 convex spherical ceiling

For radius r equal to the farthest XY footprint vertex from the bounding-box centre and requested outer trim s, use sphere radius R=(r²+s²)/(2s). Remove height d²/(R+sqrt(R²-d²)) at radial distance d from centre, equivalent to clipping the uniform relief roof to a spherical ceiling. Backing-height and lower vertices are unchanged; vertical side faces remain in their original XY planes. No added material. The cap is sampled by conforming midpoint subdivision, with the same audited mesh used for preview and STL. Synthetic tests at 0.25, 1.5, 3 and 4.25 mm passed oriented-edge and positive-volume checks, with centre roof height approximately 9.5 mm (5 mm base + 4.5 mm relief). Baking performance is not yet validated.
