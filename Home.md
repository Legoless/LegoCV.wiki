# LegoCV Implementation Progress

This documents describes the progress of OpenCV framework conversion and implementation.

### OpenCV Core

| File            | LegoCV                  | API        | Implementation | Swift |
| --------------- | ----------------------- |:----------:|:--------------:|:-----:|
| base.hpp        | Base                    | 100%       | 100%           | 0%    |
| core.hpp        | Algorithms, Operations  | 100%       | 5%             | 0%    |
| mat.hpp         | Mat                     | 90%        | 5%             | 0%    |
| persistence.hpp | Persistence             | 90%        | 10%            | 0%    |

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

Notes:
- *API is the headers that can be called in both Objective-C and Swift code*
- *Implementation of Objective-C wrappers*
- *Implementation of Swift extensions*