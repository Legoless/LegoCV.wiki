This document describes in detail the progress of OpenCV framework implementation into LegoCV framework. First priority is to convert most classes to be usable in iOS environment.

Notes:
- *API represent the headers that can be called from both Objective-C and Swift code*
- *Implementation of Objective-C wrappers*
- *Implementation of Swift extensions*
- *Not supported in LegoCV are mostly low-level C functions that are not supported in objective environment. Those parts of OpenCV will not be implemented in the future and likely have workarounds. Cuda support will be added later, if OpenCV supports it on macOS.*
- *All values are approximate and are meant to track the progress.*
- *If certain part of the OpenCV is not supported, chances are it is implemented in one of iOS or macOS frameworks.*

All OpenCV headers are listed below and are grouped under specific modules.

### OpenCV Core

| File                            | LegoCV                  | API        | Implementation | Swift     |
| ------------------------------- | ----------------------- |:----------:|:--------------:|:---------:|
| affine.hpp                      |                         | 0%         | 0%             | 0%        |
| base.hpp                        | Base                    | **100%**   | **100%**       | 0%        |
| bufferpool.hpp                  |                         | 0%         | 0%             | 0%        |
| core_c.h                        | *Not supported*         | 0%         | 0%             | 0%        |
| core.hpp                        | Algorithms, Operations  | **100%**   | **5%**         | 0%        |
| cuda_stream_accessor.hpp        | *Not supported*         | 0%         | 0%             | 0%        |
| cuda_types.hpp                  | *Not supported*         | 0%         | 0%             | 0%        |
| cuda.hpp                        | *Not supported*         | 0%         | 0%             | 0%        |
| cuda.inl.hpp                    | *Not supported*         | 0%         | 0%             | 0%        |
| cvdef.h                         | *Not supported*         | 0%         | 0%             | 0%        |
| cvstd.hpp                       | *Not supported*         | 0%         | 0%             | 0%        |
| cvstd.inl.hpp                   | *Not supported*         | 0%         | 0%             | 0%        |
| directx.hpp                     | *Not supported*         | 0%         | 0%             | 0%        |
| eigen.hpp                       |                         | 0%         | 0%             | 0%        |
| fast_math.hpp                   | *Not supported*         | 0%         | 0%             | 0%        |
| hal/*                           | *Not supported*         | 0%         | 0%             | 0%        |
| ippasync.hpp                    | *Not supported*         | 0%         | 0%             | 0%        |
| mat.hpp                         | Mat                     | **90%**    | **50%**        | 0%        |
| mat.inl.hpp                     | Mat                     | **75%**    | **50%**        | 0%        |
| matx.hpp                        | *Not supported*         | 0%         | 0%             | 0%        |
| neon_utils.hpp                  |                         | 0%         | 0%             | 0%        |
| ocl_genbase.hpp                 |                         | 0%         | 0%             | 0%        |
| ocl.hpp                         |                         | 0%         | 0%             | 0%        |
| opengl.hpp                      |                         | 0%         | 0%             | 0%        |
| operations.hpp                  | *Not supported*         | 0%         | 0%             | 0%        |
| optim.hpp                       |                         | 0%         | 0%             | 0%        |
| ovx.hpp                         | *Not supported*         | 0%         | 0%             | 0%        |
| persistence.hpp                 | Persistence             | **90%**    | **10%**        | 0%        |
| private.cuda.hpp                | *Not supported*         | 0%         | 0%             | 0%        |
| private.hpp                     | *Not supported*         | 0%         | 0%             | 0%        |
| ptr.inl.hpp                     | *Not supported*         | 0%         | 0%             | 0%        |
| saturate.hpp                    | *Not supported*         | 0%         | 0%             | 0%        |
| sse_utils.hpp                   | *Not supported*         | 0%         | 0%             | 0%        |
| traits.hpp                      | *Not supported*         | 0%         | 0%             | 0%        |
| types_c.h                       | *Not supported*         | 0%         | 0%             | 0%        |
| types.hpp                       | Base                    | **10%**    | **10%**        | 0%        |
| utility.hpp                     |                         | 0%         | 0%             | 0%        |
| va_intel.hpp                    | *Not supported*         | 0%         | 0%             | 0%        |
| version.hpp                     | *Not supported*         | 0%         | 0%             | 0%        |
| wimage.hpp                      |                         | 0%         | 0%             | 0%        |

### OpenCV Camera Calibration and 3D Reconstruction

| File                            | LegoCV                  | API        | Implementation | Swift     |
| ------------------------------- | ----------------------- |:----------:|:--------------:|:---------:|
| calib3d.hpp                     |                         | 0%         | 0%             | 0%        |

### OpenCV Features 2D

| File                            | LegoCV                  | API        | Implementation | Swift     |
| ------------------------------- | ----------------------- |:----------:|:--------------:|:---------:|
| features2d.hpp                  |                         | 0%         | 0%             | 0%        |

### OpenCV FLANN Clustering and Search in Multi-Dimensional Spaces

| File                            | LegoCV                  | API        | Implementation | Swift     |
| ------------------------------- | ----------------------- |:----------:|:--------------:|:---------:|
| flann.hpp                       |                         | 0%         | 0%             | 0%        |

### OpenCV Image Codecs

| File                            | LegoCV                  | API        | Implementation | Swift     |
| ------------------------------- | ----------------------- |:----------:|:--------------:|:---------:|
| imgcodecs_c.h                   | *Not supported*         | 0%         | 0%             | 0%        |
| ios.h                           |                         | 0%         | 0%             | 0%        |
| imgcodecs.hpp                   |                         | 0%         | 0%             | 0%        |

### OpenCV Image Processing

| File                            | LegoCV                  | API        | Implementation | Swift     |
| ------------------------------- | ----------------------- |:----------:|:--------------:|:---------:|
| distortion_model.hpp            | *Not supported*         | 0%         | 0%             | 0%        |
| hal/*                           | *Not supported*         | 0%         | 0%             | 0%        |
| imgproc_c.h                     | *Not supported*         | 0%         | 0%             | 0%        |
| imgproc.hpp                     | ImageProcessing         | **50%**    | **5%**         | 0%        |
| types_c.h                       | *Not supported*         | 0%         | 0%             | 0%        |

### OpenCV Machine Learning

| File                            | LegoCV                  | API        | Implementation | Swift     |
| ------------------------------- | ----------------------- |:----------:|:--------------:|:---------:|
| ml.hpp                          |                         | 0%         | 0%             | 0%        |

### OpenCV Object Detection

| File                            | LegoCV                  | API        | Implementation | Swift     |
| ------------------------------- | ----------------------- |:----------:|:--------------:|:---------:|
| detection_based_tracker.hpp     |                         | 0%         | 0%             | 0%        |
| objdetect_c.h                   | *Not supported*         | 0%         | 0%             | 0%        |
| objdetect.hpp                   |                         | 0%         | 0%             | 0%        |

### OpenCV Computational Photography

| File                            | LegoCV                  | API        | Implementation | Swift     |
| ------------------------------- | ----------------------- |:----------:|:--------------:|:---------:|
| photo.hpp                       |                         | 0%         | 0%             | 0%        |

### OpenCV Shape Distance and Matching

| File                            | LegoCV                  | API        | Implementation | Swift     |
| ------------------------------- | ----------------------- |:----------:|:--------------:|:---------:|
| shape.hpp                       |                         | 0%         | 0%             | 0%        |

### OpenCV Stitching

| File                            | LegoCV                  | API        | Implementation | Swift     |
| ------------------------------- | ----------------------- |:----------:|:--------------:|:---------:|
| stitching.hpp                   |                         | 0%         | 0%             | 0%        |

### OpenCV Video Analysis

| File                            | LegoCV                  | API        | Implementation | Swift     |
| ------------------------------- | ----------------------- |:----------:|:--------------:|:---------:|
| video.hpp                       |                         | 0%         | 0%             | 0%        |

### OpenCV Video IO

| File                            | LegoCV                  | API        | Implementation | Swift     |
| ------------------------------- | ----------------------- |:----------:|:--------------:|:---------:|
| cap_ios.h                       | OCVCamera               | **100%**   | **100%**       | 0%        |
| videoio_c.h                     | *Not supported*         | 0%         | 0%             | 0%        |
| videoio.hpp                     |                         | 0%         | 0%             | 0%        |

### OpenCV Video Stabilization

| File                            | LegoCV                  | API        | Implementation | Swift     |
| ------------------------------- | ----------------------- |:----------:|:--------------:|:---------:|
| videostab.hpp                   |                         | 0%         | 0%             | 0%        |

## Other

Files in this section are present in OpenCV headers, but do not fit under any of the modules.

| File                            | LegoCV                  | API        | Implementation | Swift     |
| ------------------------------- | ----------------------- |:----------:|:--------------:|:---------:|
| cvconfig.h                      | *Not supported*         | 0%         | 0%             | 0%        |
| opencv_modules.hpp              | LegoCV.h                | **100%**   | **100%**       | **100%**  |
| opencv.hpp                      | LegoCV.h                | **100%**   | **100%**       | **100%**  |
| world.hpp                       | LegoCV.h                | **100%**   | **100%**       | **100%**  |

## Unsupported Modules

The modules listed below are supported in OpenCV, but will not be supported in LegoCV.

- highgui (High-level GUI)
