This document describes in detail the progress of OpenCV framework implementation into LegoCV framework. First priority is to convert most classes to be usable in iOS environment.

Notes:
- *API represent the headers that can be called from both Objective-C and Swift code*
- *Implementation of Objective-C wrappers*
- *Implementation of Swift extensions*
- *Not supported in LegoCV are mostly low-level C functions that are not supported in objective environment. Those parts of OpenCV will not be implemented in the future and likely have workarounds. Cuda support will be added later, if OpenCV supports it on macOS.*
- *All values are approximate and are meant to track the progress.*

### OpenCV Core

| File                            | LegoCV                  | API        | Implementation | Swift |
| ------------------------------- | ----------------------- |:----------:|:--------------:|:-----:|
| affine.hpp                      |                         | 0%         | 0%             | 0%    |
| base.hpp                        | Base                    | 100%       | 100%           | 0%    |
| bufferpool.hpp                  |                         | 0%         | 0%             | 0%    |
| core_c.h                        | *Not supported*         | 0%         | 0%             | 0%    |
| core.hpp                        | Algorithms, Operations  | 100%       | 5%             | 0%    |
| cuda_stream_accessor.hpp        | *Not supported*         | 0%         | 0%             | 0%    |
| cuda_types.hpp                  | *Not supported*         | 0%         | 0%             | 0%    |
| cuda.hpp                        | *Not supported*         | 0%         | 0%             | 0%    |
| cuda.inl.hpp                    | *Not supported*         | 0%         | 0%             | 0%    |
| cvdef.h                         | *Not supported*         | 0%         | 0%             | 0%    |
| cvstd.hpp                       | *Not supported*         | 0%         | 0%             | 0%    |
| cvstd.inl.hpp                   | *Not supported*         | 0%         | 0%             | 0%    |
| directx.hpp                     | *Not supported*         | 0%         | 0%             | 0%    |
| eigen.hpp                       |                         | 0%         | 0%             | 0%    |
| fast_math.hpp                   | *Not supported*         | 0%         | 0%             | 0%    |
| Hal/*                           | *Not supported*         | 0%         | 0%             | 0%    |
| ippasync.hpp                    | *Not supported*         | 0%         | 0%             | 0%    |
| mat.hpp                         | Mat                     | 90%        | 50%            | 0%    |
| mat.inl.hpp                     | Mat                     | 75%        | 50%            | 0%    |
| persistence.hpp                 | Persistence             | 90%        | 10%            | 0%    |

### OpenCV Image Processing

| File          | LegoCV                | API        | Implementation | Swift |
| ------------- | --------------------- |:----------:|:--------------:|:-----:|
| imgproc.hpp   | OCVImageOperation     | 10%        | 5%             | 0%    |

### OpenCV Video IO

| File          | LegoCV                | API        | Implementation | Swift |
| ------------- | --------------------- |:----------:|:--------------:|:-----:|
| cap_ios.h     | OCVCamera             | 100%       | 100%           | 0%    |
| videoio_c.h   | *Not supported*       | 0%         | 0%             | 0%    |
| videoio.hpp   |                       | 0%         | 0%             | 0%    |

