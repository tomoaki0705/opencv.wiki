## building from source
* I know how painful you feel about building OpenCV from the Source
* I understand that many people wish to just download the release binary and re-use it.
* I was one of the guy feeling the exactly the same way.
* Now, I believe it's worth building OpenCV from the source.


## small run-time error
* Let's have an example
* Let's say, you were trying to do a small calibration and tried a code like below,

```cpp
#include <opencv2/opencv.hpp>
#include <iostream>
#include "main.h"

int main()
{
    using namespace cv;
    Mat imagePoints, image;
    Size patternSize;
    bool isFound;
    loadImage(image);
    detectPionts(image, imagePoints, patternSize, isFound);

    drawChessboardCorners(image, patternSize, imagePoints, isFound);
    imshow("window", image);
    waitKey(0);
    destroyAllWindows();
    return 0;
}
```

* Now, when you ran this program, you ran in to a run time error, 

![runTimeError-OpenCV](https://qiita-image-store.s3.amazonaws.com/0/12162/e299a1ec-3675-9faa-32b5-f7e94bd897bc.png)

.. with following message

```
OpenCV Error: Assertion failed (nelems >= 0) in cv::drawChessboardCorners, file C:\Users\foo\work\opencv\modules\calib3d\src\calibinit.cpp, line 2090
```

* OK, **English please** ?

## debug mode & step in
On Windows, there's widely used "step into" feature on Visual Studio.  This will let you "Step into" a function, and help you to find the error to the source. Let's try step into OpenCV

![trace00.gif](https://qiita-image-store.s3.amazonaws.com/0/12162/c661dcae-a5fe-c6d1-f05b-a420aced919e.gif)

Hmm ? something went wrong ?

This behavior happens when you use pre-built package of OpenCV.  The pre-built package (Win pack) of OpenCV include both Debug/Release version of lib/dll.  Unfortunately, for "step into" debug, debug build is not enough.  Not only the library, but you need an index which corresponds between binary assembly and text source code.
If you do a debug build of some project, Visual Studio will generate **projectname.pdb** which stores the correspondence.  Now the path of the source code is stored in an **absolute path**.  Thus, if you just use pre-built binary, this "step into" won't happen.

Now, generating pdb isn't that difficult.  You just need to **build the OpenCV from the source**.

## Error message from OpenCV
Now back to the run time error message, I have to admit that the popped message is quite useless.  It says something went wrong in ```cv::drawChessboardCorners``` function, but it's quite impossible to figure out "Why" it happened.
If you are able to step into the code, Visual Studio will let you where it happens, immediately.
For debug mode, you need to link the source correctly to debug built library.  Don't worry, [Let CMake handle it](https://github.com/tomoaki0705/opencv/wiki/Universal-OpenCV-Project)

## time to step into OpenCV
In this case, ```nelem``` was from the input points coordinate.

![trace01.gif](https://qiita-image-store.s3.amazonaws.com/0/12162/13aa55c8-1b13-e69e-f5c4-22edb31de770.gif)

Now before you arrive to ```cv::drawChessboardCorners```, you need to go through the constructor of ```InputArray```, ```InputOutputArray``` and ```cv::Size```.
```InputArray``` and ```InputOutputArray``` are called "proxy class" which handles the difference of the data type.  It was introduced from OpenCV 2.3.
Now to arrive inside the drawChessboardCorners, you need to step into and step out from the function several times.  When you see it first time, it's bit surprising since the screen jumps a lot from one to other.  You'll get use to it.

```calibinit.cpp
void cv::drawChessboardCorners( InputOutputArray _image, Size patternSize,
                            InputArray _corners,
                            bool patternWasFound )
{
    CV_INSTRUMENT_REGION()

    Mat corners = _corners.getMat();
    if( corners.empty() )
        return;
    Mat image = _image.getMat(); CvMat c_image = image;
    int nelems = corners.checkVector(2, CV_32F, true); // nelems appears here, first time.
    CV_Assert(nelems >= 0);                            // Assert appears here based on nelems
    cvDrawChessboardCorners( &c_image, patternSize, corners.ptr<CvPoint2D32f>(),
                             nelems, patternWasFound );
}
```

At last ```nelems``` appears and CV_Assert checks the value.  Based on the source, it seems that assertion happens when ```nelems``` is a negative value.  ```nelems``` is result of ```corners.checkVector``` from previous line, which check the number of elements, type, rows and cols.
In this case, the corners where supposed to be 2D coordinates based on float.  So the matrix has to be either ```2xN```, ```Nx2``` in single channel or ```1xN```,```Nx1```in 2 channels.

As a conclusion, the message ```OpenCV Error: Assertion failed (nelems >= 0)``` means **Input data is not correct**

The source of the source of the error was that my code was failing to load the data from a file.  Stupid, but at last the debug is done.


## was it WORTH building from the source code ?
The main point is that you don't need to face the mysterious message ```(nelems >= 0)``` but watch how the error happens.  When you see a run-time error from OpenCV (which happens quite often), it would be much much more (let's say 100 times more) easier if you use step in debug.

Let's build OpenCV from the source !


## Isn't it equivalent just tracing by eye ?
Yes and No.  The OpenCV functions usually have separate ```OpenCL```/```GPU(CUDA)```/```CPU``` version implementation and many functions will have different function based on the depth/channel numbers, which makes tracing by eye impossible (the functions are decided at run-time, not build-time) 

## I'm not using Windows / Visual Studio , so this article is useless, isn't it ?
No, Visual Studio is not only the IDE which supports step in debug mode.  The gdb (which is widely used in Linux distribution) Code block, CodeLite, KDevelop3 and many other IDEs supports step in debug.


* Happy OpenCV life !