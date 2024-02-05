# OpenIris user manual

# Requirements

## Hardware and OS

At the moment open iris only works on Windows platform. There are no versions available for mac or linux. The PC specs required to run open iris depend on the frame rate and camera resolution that you plan to use. For highest performance 500HZ binocular recordings we recommend an i9 processor with a base frequency above 3GHz. 

## Software

- If using Flir cameras you must download and install [Spinnaker](https://www.flir.com/products/spinnaker-sdk/?vertical=machine+vision&segment=iis) SDK before trying to run open iris. This will include the application SpinView that comes in very handy to test the cameras and debug issues.

[BFS-U3-16S2-Datasheet.pdf](OpenIris%20user%20manual%201c8bb12892924385bffbc0d69397ec7b/BFS-U3-16S2-Datasheet.pdf)

- .NET 4.8 or more recent is also required but it should be already present in most computers.

# Download and setup

1. Download latest version from (not the source code): https://github.com/ocular-motor-lab/OpenIris/releases
2. Unzip the file and locate it in a desired directory
3. Go to \Plugins folder, right-click on the *.dll files one by one, select properties, check the unblock option, and hit OK (sorry, we need to figure out a better way to do this!). 
    
    ![Untitled](OpenIris%20user%20manual%201c8bb12892924385bffbc0d69397ec7b/Untitled.png)
    
4.  Double-click on the OpenIris.exe file to open the program.
5. For tracking both eyes simultaneously, select Spinnaker Dual Camera and Start Tracking. (Make sure the two cameras are connected with the Gray cable for synchronization, otherwise, the program won’t start)

![Untitled](OpenIris%20user%20manual%201c8bb12892924385bffbc0d69397ec7b/Untitled%201.png)

For tracking one eye only or both eyes with one camera, select Spinnaker Single Camera

1. The program might prompt you to add the serial number of the cameras - please accept and continue
2. Select “File” and “Configuration” from the top bar opens the configuration page (it is also accessible from the main menu)
    
    ![Untitled](OpenIris%20user%20manual%201c8bb12892924385bffbc0d69397ec7b/Untitled%202.png)
    

**First column - General Settings:** 

- Under General Settings option D, “MaxNumberOfProcessingThreads” works best with 2
- Make sure the Debug is “False” - otherwise, the program dops frames and can’t keep up with 500Hz frame rate recording.
- If you don’t want to record the video, under General Settings option E, make the “RecordVideo” False
- If you want to record videos at a lower frame rate than the camera use the DecimateVideoRatio parameter. 1 records every frame. 2 records every other frame. 5 records one of every 5 frames.

**Second column - System Settings:**

- If in case the left and right cameras were set to the wrong eye, simply reverse the Serial numbers.
- to adjust the iris size to a bigger number, increase the “PixPerMm”
- The Spinnaker Camera can record up to 500 Hz frame rate. The program can easily track the pupil and corneal reflection and save videos up to 500 Hz. To track and record torsion online, the program can perform without dropping frames up to 250Hz.
- when increasing the frame rate, the gain needs to be adjusted for brighter images as well.

**Third column - EyeTracking Pipeline Settings**

- turn on corneal reflection by choosing blob
- the eyelid detection is not functioning properly, and I would avoid using it in this version
- adjust the eye-roi (if needed) by changing the CroppingLeftEye and CroppingRightEye
- select the pupil tracking method - I personally use Blob and Convex-Hull when using 500Hz frame rate.
- Turn on or off the torsion tracking by changing the “Calculate Torsion” option.

During the recording, watch for red or yellow color bars that may appear bottom right and left corners of the program and try to adjust the framerate or select different settings to avoid it.

# Postprocessing videos

[How to post-process videos with Open Iris](OpenIris%20user%20manual%201c8bb12892924385bffbc0d69397ec7b/How%20to%20post-process%20videos%20with%20Open%20Iris%2086fd0ed6037946cc82edc71629e0f1f6.md)