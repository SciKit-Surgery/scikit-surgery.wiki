# Surgical NAvigation Platform with PYthon (SNAPPY)

This is the home page of the wiki.

## Requirements

### Integrations

While there are advantages to having all code in one address space, or avoiding unnecessary network activity, there will also be use cases, where we just use other platforms to grab data.

 * Use PLUS if PLUS supports any device out of the box, stream to SNAPPY via OpenIGTLink
 # Use ROS if ROS supports devices out of the box, ROS has an OpenIGTLink bridge, or we parse ROS messages

### Data Capture

 * USB3 video
 * NDI Spectra, Veiga, Auora
 * Atracsys
 * NDI Certus
 * BK 5000
 * Ultrasonix
 * Buffering

### Algorithms

 * Point based registration
 * Pivot calibration
 * ICP
 * Global ICP
 * Rigid Body Transformation Manager
 * Video intrinsic calibration
 * Video stereo calibration
 * Video hand-eye calibration
 * Maria IPCAI2018
 * Surface recon (Stoyanov, Totz, OpenCV/MATLAB)
 * Ultrasound calibration (Point, Z-wire, Xiao)
 * Ultrasound reconstruction
 * FCN segmentation - or call out to some Deep Learning of some sort
 * Timing calibration
 
### Visualisation Types

 * Surface/Wireframe - colour, opacity
 * Point cloud - RGB colour per point
 * Image plane in 3D space, e.g. ultrasound
 * Calibrated video view
 * Stereo visualisation

### Guidance Utilities

 * Coordinate System Conversion - imaging, tracking, physical, Cartesian, polar
 * Triangulated Surface Manipulation - smoothing, simplify, intersection with planes
 * Image Re-sampling - non-orthogonal slicing



