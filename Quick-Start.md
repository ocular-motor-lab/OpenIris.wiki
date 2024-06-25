# System Requirements
OpenIris is written in the C# programming language and relies on OpenCV and its wrapper for C# emguC to achieve real-time binocular performance exceeding 500 frames per second. C# provides a good balance between ease of development and performance. OpenIris currently targets .Net Framework 4.8 and is developed as a Windows application, but future versions will be upgraded to target newer versions of .Net to become cross-platform and run under Windows, Linux and macOS.


# Download and Setup
To quickly install and check OpenIris features, download [the latest version of the application](https://github.com/ocular-motor-lab/OpenIris/releases).
- Download the release zip file in the desired directory
- Unzip the folder
- Inside the release folder, open the openiris.exe file
- The openiris main window will open. Select "Simulation" from the "Eye Tracking System" menu (default option) and hit Start Tracking.
- The default pupil, corneal reflection, and torsion tracking pipeline will start.

This is just an example video. To explore all the great features of the OpenIris, please read the wiki.

> [!TIP]
> In some cases, Windows requires manual permission to enable the plugins to work. On the first window of the program, under the "Eye Tracking System" drop-down menu, there should be more than three options. If you don't see more than three options, you need to enable them manually. To enable the available plugins, go to the release folder\plugins\ directory and right click on a dll file, and select more options. Under the security section, check "Unblock" and hit ok. Repeat for all dll files in the directory. 

![testdll copy](https://github.com/ocular-motor-lab/OpenIris/assets/56368456/78c4456b-dbb8-4ca9-9de5-8c3132f72073)

# Running Simulation


## different windows and default options, etc.