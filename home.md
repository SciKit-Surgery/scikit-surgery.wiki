# Surgical NAvigation Platform with PYthon (SNAPPY)

This is the home page of the wiki.

## Aim 

Support the translation of research to clinic within WEISS.

## Minutes

[Minutes from weekly meetings](Decisions).

## Applications 

It makes sense to think about what user applications SNAPPY might be used for, so we can try and answer "What does SNAPPY do?"

 - SmartLiverSurgery
 - ardavin
 - Public engagement demo (BARD)
 - endo US
 - please add more

## Alternatives

Many labs have done some sort of platform, so let's list some alternatives and think about why they do / don't meet our requirements. i.e. "What does SNAPPY do that nothing else does?"

- NifTK
- MITK
- CamiTK
- PLUS
- SlicerIGT (lots of work with PLUS, Gabor Fichtinger et al)
- IGSTK (Cleary et al. obsolete)
- CUSTUSX (Trondheim)
- IBIS (Montreal)
- jhu-cisst/cisst

## Requirements

### Integrations

 * Use PLUS if PLUS supports any device out of the box, stream to SNAPPY via OpenIGTLink
 * Use ROS if ROS supports devices out of the box, ROS has an OpenIGTLink bridge, or we parse ROS messages

So, if we use ROS or PLUS as data-sources, then we can easily receive images/tracking via the network. This is good for code modularity, but is more fiddly to launch. There will be cases where we want a single application to just run, or need everything in the same memory space, or for performance reasons we code our own python module. So, the packages below will still be needed in some way.

### Data Capture

| Feature | Notes |
| ------- | ----- |
| USB3 video | Base on opencv-python |
| NDI Spectra, Veiga, Auora | |
| Atracsys | Python wrapping C++ |
| NDI Certus | Obsolete? |
| BK 5000 | Network based? Pure python? |
| Ultrasonix | Python wrapping C++ library, 32 bit only. |
| Buffering | |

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

### Configuration

Its difficult to be fiddling with config params in the operating room. You might not have a keyboard to hand, or you might be using a touchscreen. What about just starting an app via a pre-configured config file.

 * YAML file format

### Guidance Utilities

 * Coordinate System Conversion - imaging, tracking, physical, Cartesian, polar
 * Triangulated Surface Manipulation - smoothing, simplify, intersection with planes
 * Image Re-sampling - non-orthogonal slicing

[References](./References) 


