# cookieCutter

Offline browser tool for converting closed black-on-white line art into a matching cookie cutter and embossing stamp. Open `cookieCutter.html` locally, load an image or the built-in synthetic example, adjust dimensions, generate and export binary STL files in mm.

Initial implementation uses a dependency-free raster height-field mesh, with a configurable grid pitch, rather than smooth vector polygons. Closed outer contours are required. Inspect the mask and STL in your slicer before printing. Portraits stay local. No claim of food-contact certification.

## v0.2

Generate creates lightweight preview meshes on a grid of at most 95 cells along the largest dimension; full-resolution stamp and cutter geometry is generated only when exporting. The third export, `handle.stl`, is an ergonomic revolved handle with a blind socket matching the 6 mm tall circular boss on the rear of the stamp. Default boss diameter 18 mm, radial clearance 0.25 mm, handle height 55 mm. The mount position is selected near the centroid subject to a 2 mm backing margin. Dry-fit before use; a friction fit depends on printer tolerances. The flat socket ceiling may require bridging/support; orient parts in the slicer as appropriate. Preview remains approximate; full-resolution export may still take time.

## v0.3 — flat-backed stamp

The v0.2 boss/socket connection is reversed. The stamp now has a flat rear plane with a 2.6 mm deep blind recess and a default 5 mm backing (minimum 4 mm). The handle carries a 2.2 mm tall chamfered peg, default diameter 18 mm, fitting a nominal 18.5 mm recess. Print the stamp rear down; the recess ceiling still needs bridging across the socket or suitable support. The handle can be printed grip-end down with a brim if needed. The connection is a locating slip fit, not a guaranteed friction lock; verify printer tolerances. The old v0.2 handle is incompatible.
