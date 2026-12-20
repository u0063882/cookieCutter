# cookieCutter

Offline browser tool for converting closed black-on-white line art into a matching cookie cutter and embossing stamp. Open `cookieCutter.html` locally, load an image or the built-in synthetic example, adjust dimensions, generate and export binary STL files in mm.

Initial implementation uses a dependency-free raster height-field mesh, with a configurable grid pitch, rather than smooth vector polygons. Closed outer contours are required. Inspect the mask and STL in your slicer before printing. Portraits stay local. No claim of food-contact certification.

## v0.2

Generate creates lightweight preview meshes on a grid of at most 95 cells along the largest dimension; full-resolution stamp and cutter geometry is generated only when exporting. The third export, `handle.stl`, is an ergonomic revolved handle with a blind socket matching the 6 mm tall circular boss on the rear of the stamp. Default boss diameter 18 mm, radial clearance 0.25 mm, handle height 55 mm. The mount position is selected near the centroid subject to a 2 mm backing margin. Dry-fit before use; a friction fit depends on printer tolerances. The flat socket ceiling may require bridging/support; orient parts in the slicer as appropriate. Preview remains approximate; full-resolution export may still take time.
