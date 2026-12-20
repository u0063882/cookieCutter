# cookieCutter

Offline browser tool for converting closed black-on-white line art into a matching cookie cutter and embossing stamp. Open `cookieCutter.html` locally, load an image or the built-in synthetic example, adjust dimensions, generate and export binary STL files in mm.

Initial implementation uses a dependency-free raster height-field mesh, with a configurable grid pitch, rather than smooth vector polygons. Closed outer contours are required. Inspect the mask and STL in your slicer before printing. Portraits stay local. No claim of food-contact certification.
