I know how painful you feel about building OpenCV from the Source
I understand that many people wish to just download the release binary and re-use it.
I was one of the guy feeling the exactly the same way.

Still, I believe it's worth to tell you that building OpenCV from the source is worth doing it.


Let's have an example

Let's say, you were trying to use such a calibration function

```cpp
inputCoordinates(windowName, inputBuffers);

cv::drawChessBoardCorners(foo, bar, inputBuffers, rvec, tvec);
```

Now, when you ran this program, you ran in to a run time error, with following message

```
OpenCV Error: Assertion failed (nelems >= 0) in cv::drawChessboardCorners, file C:\Users\foo\work\opencv\modules\calib3d\src\calibinit.cpp, line 2090
```

Now, what is this ?

### Debug Mode
On Windows, there's wide used Visual Studio debug mode.
This will let you to "Step in" to a function, and help you to find the error to the source.

Thus, if you just use pre-built binary, this "step-in" won't happen.

The main reason is that OpenCV pre-built library doesn't include Debug mode library.
Even if it did, the ```pdb``` file doesn't make sense to help you at all.



The debug mode dll has it's original function name embedded in the library.
In release mode, this symbol is stripped and converted to a random name such like 912u12ujidj1kljlkdfl@klsdjfkldjlk@jldksjflo
Also, in debug mode, a ```pdb``` file is generated on Windows, which tells you the correspondence between the binary location and the source code where it comes from.


Now back to the run time error message, I have to admit that the shown information is quite useless.
It saya something went wrong in ```cv::drawChessboardCorners``` function, but it's quite impossible to figure out "Why" it happened.
If you are able to step-in, Visual Studio will let you where it happens, immediately.


In this case, ```nelem``` was from the input points coordinate.
I forgot that the coordinates were stored in ```std::vector<std::Mat>```, so I should use ```inputBuffers[i]``` for the input coordinates.


If I was only using the pre-built binary, I had to download the source code, search for the file and the line where it happened.

**THIS IS HEADACHE** I wrote it in bold type and I wrote it for good reason.
**THIS IS HEADACHE** I wrote it twice and it **MEANS**.



Now building OpenCV isn't that headache thing.
If you aren't using "special" compiler, usually, it build with out any effort.
Just cmake, and make it.  That's all.




