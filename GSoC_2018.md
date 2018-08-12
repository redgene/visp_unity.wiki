## Google Summer of Code 2018
This page covers the overview of work done during the last 3-4 months on this project along with respective pull requests, targets met and future work. 
Other pages of this wiki (Introduction, Generating DLL and Unity Demo) contain detailed explanation on how to use ViSP functions in Unity by demonstrating Augmented Reality and Model-based Tracking.

Mentors for this project:
* Marc Pouliquen
* Florian Berton

Relevant links for this project:
* [ViSP GSoC 2018 Projects (wiki) page](https://github.com/lagadic/visp/wiki/GSoC_2018) 
* [ViSP GSoC 2018 Discussion page](https://groups.google.com/forum/#!forum/visp-gsoc-2018) 

## Work timeline:
I started working on this project in mid-February and main task was to develop an interface between ViSP libraries and Unity. First part was to get familiar the work done on this last year, which involved: learning to use unmanaged native plugins with Unity and then testing the code for 3D-to-2D projection (using ViSP functions in a wrapper) in Unity.
During this time, other than work in Unity, I worked on creating a tutorial using ViSP and MATLAB [issue #143](https://github.com/lagadic/visp/issues/143) and proposed a solution in the [PR #321](https://github.com/lagadic/visp/pull/321) which is available [here](http://visp-doc.inria.fr/doxygen/visp-daily/tutorial-visp-matlab.html).

By 21st of Feb, I had developed the part wherein vpDetectorAprilTag class was used to return 0/1 depending on whether an AprilTag was present or not. An important point to note was that the image had to be flipped horizontally because of the difference in coordinate systems in Unity and Camera frame. You might notice this in the code (vispWrapper): every frame that the wrapper receives is first flipped before any computation is done on it.

Next step involved performing camera calibration using openCV to adapt unity camera to the intrinsics of the real camera (Camera parameters are sent to the wrapper and one can set these in Unity itself). By the starting of march, I had created a [video](https://www.youtube.com/watch?v=DKYmXwSgiG4), where a GameObject (sphere) was inserted at the centre of AprilTag and by the end of the month, rotation of object was also done. The occlusion of cube was solved afterwards (using a pivot point in Unity).

[![First demonstration](https://img.youtube.com/vi/DKYmXwSgiG4/0.jpg)](https://www.youtube.com/watch?v=DKYmXwSgiG4)

Notice in the video that frame-rate observed in Unity is very slow and this issue was resolved later by limiting the number of function calls to wrapper from Unity to just one.

From May to Mid-June, we worked on AR part (using Orthographic camera in Unity). Scaling of the object was done according to the size of AprilTags' diagonals. Better methods are to be introduced to make it look more realistic.
* PR #11 contains the above mentioned changes: https://github.com/lagadic/visp_unity/pull/11

After this part, we started working on the Model-based tracking part and had to use a cube (side length 12 cm), and an AprilTag was pasted on one of its face for pose estimation.

User can now set the camera parameters, tracker type and select visibility of edges right from Unity itself. This work was completed by mid-July and a clear [demonstration video](https://www.youtube.com/watch?v=uBRZQMREi-E) was made.
Lines are used in Unity to represent edges. Another issue observed here was that the edges that were not detected, lines stayed did not disappear: this issue was also resolved by the end of July.

* PR #13 contains the above mentioned changes: https://github.com/lagadic/visp_unity/pull/13 for Issue #12 https://github.com/lagadic/visp_unity/issues/12

[![Second demonstration](https://img.youtube.com/vi/uBRZQMREi-E/0.jpg)](https://www.youtube.com/watch?v=uBRZQMREi-E)

This part was really interesting as it involved understanding the functions and then implementing them in Unity as well as in the wrapper. 

By the starting of August, we started building the application made in Unity for Android/iOS. This last part is still in progress, as the following issues need to be resolved:
* Unity cross-compiles C# code and links C++ plugins using IL2CPP (Intermediate Language To C++). IL2CPP requires Android NDK specifically version r13 otherwise it gives error. Also note that, even with the latest Unity (2018), IL2CPP supports only Android NDK r13.
* So, it makes sense to cross-compile ViSP with only Android NDK r13 but ViSP requires Android NDK minimum version to be r16+ (link to CMake). openCV 3.4 compiled with NDK r13 and generated Native opencv shared objects (.so files).

<img src="" width="400" align="center">

## Future work
Other than building the application for mobile devices, we can literally port any functionality that ViSP supports that can benefit the community that uses Unity for application development. Some of them are listed below:
* Markerless model-based tracking using ViSP in Unity
* 