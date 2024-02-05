# OpenIris Plugin Development manual

These are instructions to create DLL with a plugin in openiris, within changing the source code and recompiling openiris itself. If creating a new system within openiris, skip steps 1 and 2. 

# Setup the plugin project

I have not tested yet to use the newer. NET. Still using **framework**. It’s confusing! It has changed a lot since I started the project. 

## Option 1- Download (or checkout) the example plugin from Github (NOT READY)

[https://github.com/ocular-motor-lab/OpenIrisPluginExample](https://github.com/ocular-motor-lab/OpenIrisPluginExample)

Set language version ….

## Option 2 -Create a Project for a .NET framework class library from scratch.

1. Set the language to 8.0 at least (I love Nullable types) by editing the csproj file:
    
    ![Untitled](OpenIris%20Plugin%20Development%20manual%20411eacd5d60840b0969d23292669ce50/Untitled.png)
    
2. Add references to the project
    - browse and look for OpenIrisLib.dll in the open iris folder.
    - assembly for System.ComponentModel. Composition.
    - assembly for System.ServiceModel.
    - Add Nuget package for [Emgu.CV](http://Emgu.CV). Make sure you add version 4.1.1.3497. OpenIris is not yet compatible with newer versions.
        
        ![Untitled](OpenIris%20Plugin%20Development%20manual%20411eacd5d60840b0969d23292669ce50/Untitled%201.png)
        

# Configure the project for debugging

1. Download OpenIris [Open Iris download builds](https://www.notion.so/Open-Iris-download-builds-d17d9ab10e954948b12ee61cd48b1efd?pvs=21) 
2. Change the output folder to the plugin folder of openiris
    
    ![Untitled](OpenIris%20Plugin%20Development%20manual%20411eacd5d60840b0969d23292669ce50/Untitled%202.png)
    
3. Set the debug action to start OpenIris.exe
    
    ![Untitled](OpenIris%20Plugin%20Development%20manual%20411eacd5d60840b0969d23292669ce50/Untitled%203.png)
    

# Programming a new Eye Tracking System (cameras) plugin

## 1. Create a camera class (or just one an existing one)

Implement a wrapper class for your camera. Needs to override a few methods.

<aside>
⚠️ One key thing is to make the camera class provide the right timestamps for the images. Specially if there are multiple cameras.
1- Timestamps need to be always increasing but they may start at any number of seconds.
2- Frame numbers must increase as well. If there are multiple cameras. It is up to the system to generate matching images with matching frame numbers. OpenIris expects that frames may be dropped from one camera but not the other on occasions. So it relies on the frame numbers to pair them up appropriately.

</aside>

Inherit from CameraEye and add the necessary fields

```csharp
 public class CameraEyeExample : CameraEye, IMovableImageEyeSource
    {
        VideoCapture camera;
        ulong frameCounter;
...
```

Create the constructor and override the start, stop, and dispose methods

```csharp

public CameraEyeExample()
  {
      // constructor. DO NOT START GRABBING IMAGES HERE

      camera = new VideoCapture();
  }

  public override void Start()
  {
      frameCounter = 0;

      // Initialize the framesize and the framerate of the camera
      // The image grabber will need this and complain if it is not there.
      // For some cameras this may need to happen after starting them. 
      FrameSize = new Size(
          (int)camera.GetCaptureProperty(CapProp.FrameWidth),
          (int)camera.GetCaptureProperty(CapProp.FrameHeight));

      FrameRate = camera.GetCaptureProperty(CapProp.Fps);

      // code to start the camera
      camera.Start();
  }

  public override void Stop()
  {
      // code to stop the camera
      // This call must also make sure that if a camera
      // is blocked in a grab image call. Common in many APIs
      // That the camera will unblock and finish without error.
      camera.Stop();
  }

  #region IDisposable interface (optional)

  protected virtual void Dispose(bool disposing)
  {
      // This method is called whenever eye tracking is stopped
      // First, stop will be called for each camera
      // Then, dispose is called

      if (disposing)
      {
          // Dispose here of managed objects

          base.Dispose(disposing);
      }
  }
  #endregion

```

Implement the GrabImageFromCameraMethod

```csharp

protected override ImageEye GrabImageFromCamera()
{
    //
    // Retrieve next received image
    //

    // Create a new ImageEye object with a new ImageEyeTimestamp
    //
    // To properly detect if there has been dropps OpenIris expects the 
    // timestamp property FrameNumber to start at 1 and increase 1 for each frame the camera
    // has captured. 
    //
    // If there are two cameras, they need a common frame number for matching frames.
    // The eye tracking system class will have to take care of this
    // when creating and starting both cameras.

    // This method needs to be BLAZING FAST! so do not do anything extra here or frames
    // will be dropped. 

    var image = camera.QueryFrame().ToImage<Gray, byte>();

    // Create the timestamp. Ideally use information from the camera API! 
    // Instead of relying on windows timing for timestamps. 
    var timeStamp = new ImageEyeTimestamp
    (
        // Timestamp in seconds from the camera clock ideally
        seconds: EyeTrackerDebug.TimeElapsed.TotalSeconds,
        // Main frame number, starts at 1 when camera is started
        // Needs to match between cameras
        frameNumber: frameCounter++,
        // Raw frame number from the camera. It starts at some arbitrary number
        // Does not need to match the other camera
        frameNumberRaw: frameCounter
    );

    return new ImageEye(image, Eye.Both, timeStamp, null);
}
```

Optionally implement the  IMovableImageEyeSource interface

```csharp
#region IMovableImageEyeSource interface (optional)
public void Center(PointF center)
{
    // Typically move the ROI of the camera to get it centered around the eye
}

public void Move(MovementDirection direction)
{
    // Typically move the ROI of the camera by one step in the direction indicated
    // Arbitrary what the step may be. This will be linked to the buttons int he UI 
    // to push in either direction
}
#endregion
```

Optionally add infor for Debugging

```csharp
// Arbitrary object with information about the camera
// It will be converted to string using ToString and displayed in the debug tab
public virtual object Info { get { return string.Empty; } }
```

## 2. Create and Eye tracking system class

The new class must inherit from EyeTrackingSystemBase and must have a few attributes attached to it. See below an example for a new system called "Example". This attributes will make this system available in the configuration of open iris as long as a DLL containing this class is in the OpenIris plugin folder. 

```csharp
 [Export(typeof(IEyeTrackingSystemBase)), PluginDescriptionEyeTrackingSystem("Example", typeof(EyeTrackingSystemSettings))]
    public class EyeTrackingSystemExample: EyeTrackingSystemBase 
    {
		...
```

Optionally, it is possible to create a custom settings class that will automatically generate the necessary UI in the settings menu of openiris and also add them to the settings file that gets saved and read every time the application starts. When doing that, the attribute PluginDescriptionEyeTrackingSystem needs to be changed to include the new typeof with the custom settings class. 

```csharp
 [Export(typeof(EyeTrackingSystem)), PluginDescriptionEyeTrackingSystem("Example", typeof(EyeTrackerSystemSettingsMegaTracker))]
    public class EyeTrackingSystemMegaTracker : EyeTrackingSystem
    {
		...
```

The settings class has to inherit from EyeTrackingSystemSettings, and each public property has to follow a particular pattern to work properly. See the below example. 

```csharp
public class EyeTrackingSystemExampleSettings : EyeTrackingSystemSettings
{
    public EyeTrackingSystemExampleSettings()
    {
        // Use the constructor to change the default values of the inherited settings
        Eye = Eye.Both;
        PixPerMm = 2;
    }

    // Add new settings here following this exact pattern
    // You can change the text in the category, the text in the description, 
    // the Name of the setting (Both the public property (capitalized) and the private field (not capitalized),
    // and the default value. 

    [Category("A category of settings"), Description("Description of the setting that will show up in the property grid.")]
    public string OneSetting { get => oneSetting; set => SetProperty(ref oneSetting, value, nameof(OneSetting)); }
    private string oneSetting = "The value of one setting"; // Default value

    [Category("A category of settings"), Description("Description of the setting that will show up in the property grid.")]
    public float AnotherSetting { get => anotherSetting; set => SetProperty(ref anotherSetting, value, nameof(AnotherSetting)); }
    private float anotherSetting = 10f; // Default value

    [Category("Another category of settings"), Description("Description of the setting that will show up in the property grid.")]
    public Eye SelectedEye { get => selectedEye; set => SetProperty(ref selectedEye, value, nameof(SelectedEye)); }
    private Eye selectedEye = Eye.Left; // Default value

}
```

![Untitled](OpenIris%20Plugin%20Development%20manual%20411eacd5d60840b0969d23292669ce50/Untitled%204.png)

## 3. Override virtual methods in the EyeTrackingSystem class

To implement the custom functionality of the system there are other virtual methods that can be implemented. You must at least implement CreateCameras. The others are optional.

```jsx
/// <summary>
    /// New eye tracking system class. Intended to take care of loading 
    /// </summary>
    [Export(typeof(EyeTrackingSystemBase)), PluginDescriptionEyeTrackingSystem("Example", typeof(EyeTrackingSystemExampleSettings))]
    public class EyeTrackingSystemExample : EyeTrackingSystemBase
    {
        // An eye tracking system will typicall save referneces to the cameras
        CameraEyeExample camera;

        public override EyeCollection<CameraEye> CreateAndStartCameras()
        {
            // Cast the Settings of the eye tracking system to the appropriate class to access all the custom
            // settings.
            var settings = Settings as EyeTrackingSystemExampleSettings;

            // Create the camera or camera objects
            camera = new CameraEyeExample
            {
                // Setup if this camera sees both eyes, the left, or the right eye
                WhichEye = Eye.Both,
                // Setup the orientation of the camera. Images will be flipped and rotated accordingly.
                CameraOrientation = CameraOrientation.Upright
            };

            // This method needs to start the cameras. Each eye tracking system
            // must do it here so, if there are multiple cameras they can be synchronized
            camera.Start();

            switch (settings.Eye)
            {
                case Eye.Both:
                    return new EyeCollection<CameraEye>(camera);
                case Eye.Left:
                    return new EyeCollection<CameraEye>(camera, null);
                case Eye.Right:
                    return new EyeCollection<CameraEye>(null, camera);
            }
            return null;
        }

        public override EyeCollection<ImageEye> PreProcessImagesFromCameras(EyeCollection<ImageEye> images)
        {
            // This is entirely optional
            // Most often used to split an image from a single camera into two images, one for each eye.

            var roiLeft = new Rectangle(images[Eye.Both].Size.Width / 2, 0, images[Eye.Both].Size.Width / 2, images[Eye.Both].Size.Height);
            var roiRight = new Rectangle(0, 0, images[Eye.Both].Size.Width / 2, images[Eye.Both].Size.Height);

            var imageLeft = images[Eye.Both].Copy(roiLeft);
            imageLeft.WhichEye = Eye.Left;
            var imageRight = images[Eye.Both].Copy(roiRight);
            imageRight.WhichEye = Eye.Right;
            return new EyeCollection<ImageEye>(imageLeft, imageRight);
        }
    }
```

1. How to initialize the cameras "CreateCameras"
    
    This will go together most often with the implementation of a new class for the cameras that inherits from CameraEye. This class only needs to implement 3 methods to start, stop and get images. 
    
2. How to preprocess images from the camera "PreProcessImagesFromCameras"
3. How to initialize the videos recorded from this system "CreateVideos"
4. How to preprocess images from videos recorded with this system (like reading the timestamps from the pixels) "PreProcessImagesFromVideos"
5. How to initialize a head tracker "CreateHeadDataSource"
6. How to post process images or data for example to add additional data fields "PostProcessImages". Here is important to take into account that the ImageEye class has a generic field "ImageSourceData" where anything can be attached to the image and carried around all the pipeline. So when you get to postprocessimages you can add to the extra data fields that will get written to the data file. 
7. How to Open a custon UI for the system "OpenEyeTrackingSystemUI"
8. How to add a custom menu for the system
    
    ```matlab
    public override ToolStripMenuItem[] GetToolStripMenuItems()
            {
                var menu1 = new ToolStripMenuItem();
                menu1.Text = "test1";
                menu1.ShortcutKeys = Keys.F11;
                menu1.Click += (o, e) =>
                {
                    MessageBox.Show("hello! f11 pressed");
                };
    
                return new ToolStripMenuItem[]
                {
                    menu1
                };
            }
    ```
    

## 4. Test

When running you should be able to see the Example eye tracking system in the drop down menu. Or whichever name you updated it to.

![Untitled](OpenIris%20Plugin%20Development%20manual%20411eacd5d60840b0969d23292669ce50/Untitled%205.png)

# Programming a new Processing Pipeline plugin

## 1. Create a EyeTrackingPipeline class

The new class must inherit from EyeTrackingPipelineBaseand must have a few attributes attached to it. See below an example for a new pipeline called "Example". This attributes will make this system available in the configuration of open iris as long as a DLL containing this class is in the OpenIris plugin folder. 

```csharp
 [Export(typeof(EyeTrackingPipelineBase)), PluginDescriptionAttribute("Example", typeof(EyeTrackingPipelineExampleSettings))]
    public sealed class EyeTrackingPipelineExample : EyeTrackingPipelineBase, IDisposable
    {
...
```

Then implement the process method. Gets an image, the calibration parameters and must output the data and optionally an image for torsion. Make it null if not doing torsion.

```csharp
public override (EyeData data, Image<Gray, byte>? imateTorsion) Process(ImageEye imageEye, EyeCalibration eyeCalibrationParameters)
        {
...
```

See below for full example of pipeline class. 

<aside>
🚨 Be aware that this Process method must be threadsafe. It will be called in parallel for different image frames. So careful saving state in the class.

</aside>

## 2. Create a Settings class for your pipeline

- EXAMPLE CODE OF JOM pipeline
    
    ```csharp
    //-----------------------------------------------------------------------
    // <copyright file="ImageEyeProcess.cs">
    //     Copyright (c) 2014-2023 Jorge Otero-Millan, Johns Hopkins University, University of California, Berkeley. All rights reserved.
    // </copyright>
    //-----------------------------------------------------------------------
    namespace OpenIris
    {
    #nullable enable
    
        using Emgu.CV;
        using Emgu.CV.Structure;
        using System;
        using System.Drawing;
        using System.ComponentModel;
        using System.ComponentModel.Composition;
        using OpenIris.ImageProcessing;
        using System.Windows.Forms;
        using System.Collections.Generic;
        using Emgu.CV.UI;
        using OpenIris.UI;
    
        /// <summary>
        /// Class in charge of processing images and tracking the pupil and iris to obtain the eye
        /// position and the torsion angle.
        /// </summary>
        [Export(typeof(EyeTrackingPipelineBase)), PluginDescriptionAttribute("JOM", typeof(EyeTrackingPipelineJOMSettings))]
        public sealed class EyeTrackingPipelineJOM : EyeTrackingPipelineBase, IDisposable
        {
            private readonly PupilTracking pupilTracker;
            private readonly CornealReflectionTracking cornealReflectionTracker;
            private readonly PositionTrackerEllipseFitting positionTracker;
            private readonly EyeLidTracking eyeLidTracker;
            private readonly TorsionTracking torsionTracker;
            private readonly EyeTrackerMask eyeTrackerMask;
            private readonly IrisTracker irisTracker;
    
            /// <summary>
            /// Initializes a new instance of the ImageEyeProcess class.
            /// </summary>
            private EyeTrackingPipelineJOM()
            {
                pupilTracker = new PupilTracking();
                cornealReflectionTracker = new CornealReflectionTracking();
                positionTracker = new PositionTrackerEllipseFitting();
                eyeLidTracker = new EyeLidTracking();
                torsionTracker = new TorsionTracking();
                irisTracker = new IrisTracker();
                eyeTrackerMask = new EyeTrackerMask();
            }
    
            /// <summary>
            /// Dispose objects.
            /// </summary>
            public override void Dispose()
            {
                pupilTracker.Dispose();
                cornealReflectionTracker.Dispose();
                base.Dispose();
            }
    
            /// <summary>
            /// Processes the current image to get the eye movement data.
            /// </summary>
            /// <param name="imageEye">Image from current frame.</param>
            /// <param name="eyeCalibrationParameters">Calibration info.</param>
            /// <param name="trackingSetting">Configuration parameters.</param>
            /// <returns>The data obtained from processing the image.</returns>
            public override (EyeData data, Image<Gray, byte>? imateTorsion) Process(ImageEye imageEye, EyeCalibration eyeCalibrationParameters)
            {
                if (imageEye is null) throw new ArgumentNullException(nameof(imageEye));
                if (eyeCalibrationParameters is null) throw new ArgumentNullException(nameof(eyeCalibrationParameters));
                var settings = Settings as EyeTrackingPipelineJOMSettings ?? throw new ArgumentNullException(nameof(Settings));
    
                // Copy the calibration variables just in case they change during the processing to avoid
                // inconsistencies The next frame will use the updated calibration
                var eyeModel = eyeCalibrationParameters.EyePhysicalModel;
                var referencePupil = eyeCalibrationParameters.ReferenceData.Pupil;
                var referenceTorsionImage = eyeCalibrationParameters.ImageTorsionReference;
                var eyeROI = imageEye.WhichEye == Eye.Left ? settings.CroppingLeftEye : settings.CroppingRightEye;
                var irisRadius = (imageEye.WhichEye == Eye.Left) ? settings.IrisRadiusPixLeft : settings.IrisRadiusPixRight;
    
                // Cropping rectangle and eye ROI (minimum size 20x20 pix)
                eyeROI = new Rectangle(
                    new Point(eyeROI.Left, eyeROI.Top),
                    new Size((imageEye.Size.Width - eyeROI.Left - eyeROI.Width), (imageEye.Size.Height - eyeROI.Top - eyeROI.Height)));
                eyeROI.Intersect(imageEye.Image.ROI);
                if (eyeROI.Width < 20 || eyeROI.Height < 20) return (new EyeData()
                {
                    WhichEye = imageEye.WhichEye,
                    Timestamp = imageEye.TimeStamp,
                    ImageSize = imageEye.Size,
                    ProcessFrameResult = ProcessFrameResult.MissingPupil,
                }, null);
    
                // 1 - Quick search of the pupil
                var pupilAprox = pupilTracker.FindPupil(imageEye, eyeROI, settings);
                EyeTrackerDebug.TrackProcessingTime("FindPupil");
                if (pupilAprox.IsEmpty) return (new EyeData()
                {
                    WhichEye = imageEye.WhichEye,
                    Timestamp = imageEye.TimeStamp,
                    ImageSize = imageEye.Size,
                    ProcessFrameResult = ProcessFrameResult.MissingPupil,
                }, null);
    
                // Provisional eye model if there is none from calibration
                if (eyeModel.IsEmpty) eyeModel = new EyePhysicalModel(pupilAprox.Center, (float)irisRadius * 2);
    
                // 2 - Eyelid tracking
                var eyelids = eyeLidTracker.FindEyelids(imageEye, pupilAprox, eyeModel, settings);
                var filteredEyelids = eyeLidTracker.UpdateFilteredEyelids(eyelids, eyeModel);
                EyeTrackerDebug.TrackProcessingTime("FindEyeLids");
    
                // 3 - Corneal reflection tracker
                var cornealReflections = cornealReflectionTracker.FindCornealReflections(imageEye, pupilAprox, settings);
                EyeTrackerDebug.TrackProcessingTime("FindCRs");
    
                // 4 - Mask of reflections and eyelids
                var eyeMask = this.eyeTrackerMask.GetMask(imageEye, filteredEyelids, eyeModel, settings);
                EyeTrackerDebug.TrackProcessingTime("GetMask");
    
                // 5 - Refine the pupil position
                var pupil = positionTracker.CalculatePosition(imageEye, eyeMask, pupilAprox, referencePupil, settings);
                EyeTrackerDebug.TrackProcessingTime("CalculatePosition");
    
                // 6 - Find the iris
                var iris = this.irisTracker.FindIris(imageEye, pupil, settings);
                EyeTrackerDebug.TrackProcessingTime("UpdateIris");
    
                // 7 - Calculate torsion angle
                var torsionAngle = torsionTracker.CalculateTorsionAngle(imageEye, eyeModel, referenceTorsionImage, eyeMask, pupil, iris, settings, out Image<Gray, byte>? imageTorsion, out double dataQuality);
                EyeTrackerDebug.TrackProcessingTime("CalculateTorsionAngle");
    
                // Create the data structure
                var eyeData = new EyeData()
                {
                    WhichEye = imageEye.WhichEye,
                    Timestamp = imageEye.TimeStamp,
                    ImageSize = imageEye.Size,
                    ProcessFrameResult = ProcessFrameResult.Good,
    
                    Pupil = pupil,
                    Iris = iris,
                    CornealReflections = cornealReflections,
                    TorsionAngle = torsionAngle,
                    Eyelids = eyelids,
                    DataQuality = dataQuality,
                };
    
                return (eyeData, imageTorsion);
            }
    
            /// <summary>
            /// Get the list of tracking settings that will be shown as sliders in the setup UI.
            /// </summary>
            /// <returns></returns>
            public override List<(string text, RangeDouble range, string settingName)>? GetQuickSettingsList()
            {
                var theSettings = Settings as EyeTrackingPipelineJOMSettings ?? throw new InvalidOperationException("bad settings");
    
                return WhichEye switch
                {
                    Eye.Left => new List<(string text, RangeDouble range, string SettingName)>
                        {
                            ("Pupil threshold (px)",    new RangeDouble(0, 255),                        nameof(theSettings.DarkThresholdLeftEye)),
                            ("CR threshold (px)",       new RangeDouble(0, 255),                        nameof(theSettings.BrightThresholdLeftEye)),
                            ("Iris radius (px)",        new RangeDouble(0, theSettings.MaxIrisRadPixd), nameof(theSettings.IrisRadiusPixLeft)),
                            ("Min Pup radius (mm)",     new RangeDouble(0, theSettings.MaxIrisRadmm),   nameof(theSettings.MinPupRadmm)),
                            ("Max Pup radius (mm)",     new RangeDouble(0, theSettings.MaxIrisRadmm),   nameof(theSettings.MaxPupRadmm)),
                            ("Min CR radius (mm)",      new RangeDouble(0, theSettings.MaxIrisRadmm),   nameof(theSettings.MinCRRadmm)),
                            ("Max CR radius (mm)",      new RangeDouble(0, theSettings.MaxIrisRadmm),   nameof(theSettings.MaxCRRadmm)),
                        },
                    Eye.Right => new List<(string text, RangeDouble range, string SettingName)>
                        {
                            ("Pupil threshold (px)",    new RangeDouble(0, 255),                        nameof(theSettings.DarkThresholdRightEye)),
                            ("CR threshold (px)",       new RangeDouble(0, 255),                        nameof(theSettings.BrightThresholdRightEye)),
                            ("Iris radius (px)",        new RangeDouble(0, theSettings.MaxIrisRadPixd), nameof(theSettings.IrisRadiusPixRight)),
                            ("Min Pup radius (mm)",     new RangeDouble(0, theSettings.MaxIrisRadmm),   nameof(theSettings.MinPupRadmm)),
                            ("Max Pup radius (mm)",     new RangeDouble(0, theSettings.MaxIrisRadmm),   nameof(theSettings.MaxPupRadmm)),
                            ("Min CR radius (mm)",      new RangeDouble(0, theSettings.MaxIrisRadmm),   nameof(theSettings.MinCRRadmm)),
                            ("Max CR radius (mm)",      new RangeDouble(0, theSettings.MaxIrisRadmm),   nameof(theSettings.MaxCRRadmm)),
                        },
                    _ => throw new Exception("Wrong eye."),
                };
            }
        }
    
    #pragma warning disable CS1591 // Missing XML comment for publicly visible type or member
    
        [Serializable]
        public class EyeTrackingPipelineJOMSettings : EyeTrackingPipelinePupilCRSettings
        {
            #region General tracking settings
    
            [Category("General tracking settings"), Description("Value indicating whether to use Geometric transformation or not.")]
            public bool UseGeometricTransformation { get => useGeometricTransformation; set => SetProperty(ref useGeometricTransformation, value, nameof(UseGeometricTransformation)); }
            private bool useGeometricTransformation = false;
    
            #endregion General tracking settings
    
            #region Pupil tracking settings
    
            [Category("Pupil tracking settings"), Description("Method to track the pupil.")]
            public PupilTracking.PupilTrackingMethod PupilTrackingMethod { get => pupilTrackingMethod; set => SetProperty(ref pupilTrackingMethod, value, nameof(PupilTrackingMethod)); }
            private PupilTracking.PupilTrackingMethod pupilTrackingMethod = PupilTracking.PupilTrackingMethod.Blob;
    
            [Category("Pupil tracking settings"), Description("Method to track the position.")]
            public PositionTrackerEllipseFitting.PositionTrackingMethod PositionTrackingMethod { get => positionTrackingMethod; set => SetProperty(ref positionTrackingMethod, value, nameof(PositionTrackingMethod)); }
            private PositionTrackerEllipseFitting.PositionTrackingMethod positionTrackingMethod = PositionTrackerEllipseFitting.PositionTrackingMethod.EllipseFitting;
    
            #endregion Pupil tracking settings
    
            #region Corneal reflection tracking settings
    
            [Category("Corneal Reflection tracking settings"), Description("Method to track the CR.")]
            public CornealReflectionTracking.CornealReflectionTrackingMethod CornealReflectionTrackingMethod { get => cornealReflectionTrackingMethod; set => SetProperty(ref cornealReflectionTrackingMethod, value, nameof(CornealReflectionTrackingMethod)); }
            private CornealReflectionTracking.CornealReflectionTrackingMethod cornealReflectionTrackingMethod = CornealReflectionTracking.CornealReflectionTrackingMethod.Blob;
    
            #endregion corneal reflection tracking settings
    
            #region EyeLid tracking settings
    
            [Category("EyeLid tracking settings"), Description("Method to track the EyeLid.")]
            public EyeLidTracking.EyeLidTrackingMethod EyelidTrackingMethod { get => eyelidTrackingMethod; set => SetProperty(ref eyelidTrackingMethod, value, nameof(EyelidTrackingMethod)); }
            private EyeLidTracking.EyeLidTrackingMethod eyelidTrackingMethod = EyeLidTracking.EyeLidTrackingMethod.None;
    
            #endregion EyeLid tracking settings
    
            #region Torsion tracking settings
    
            [Category("Torsion settings"), Description("Should we calculate torsion.")]
            public bool CalculateTorsion { get => calculateTorsion; set => SetProperty(ref calculateTorsion, value, nameof(CalculateTorsion)); }
            private bool calculateTorsion = true;
    
            [Category("Torsion settings"), Description("Current radius of the left iris.")]
            public double IrisRadiusPixLeft
            {
                get => irisRadiusPixLeft;
    
                set => SetProperty(ref irisRadiusPixLeft, Math.Min(value, MaxIrisRadPixd), nameof(IrisRadiusPixLeft));
            }
            private double irisRadiusPixLeft = 80;
    
            [Category("Torsion settings"), Description("Current radius of the right iris.")]
            public double IrisRadiusPixRight
            {
                get => irisRadiusPixRight;
                set => SetProperty(ref irisRadiusPixRight, Math.Min(value, MaxIrisRadPixd), nameof(IrisRadiusPixRight));
            }
            private double irisRadiusPixRight = 80;
    
            // [Browsable(false)]
            public int MaxIrisRadPixd { get { return (int)Math.Ceiling(maxIrisRadmm / MmPerPix); } }
    
            [Category("Torsion settings"), Description("Maximum radius of the iris in milimiters.")]
            [NeedsRestarting]
            public double MaxIrisRadmm { get => maxIrisRadmm; set => SetProperty(ref maxIrisRadmm, value, nameof(MaxIrisRadmm)); }
            private double maxIrisRadmm = 15;
    
            /// <summary>
            /// Pixel with of the iris images used for the cross correlation. The iris
            /// pattern is resized to a fixed size for two reasons. First, to keep processing time 
            /// constant. Second, to account for pupil size changes. 
            /// Better make it a multiple of 4. A typical value is 40. 60 or 80 will give better results
            /// but may be too computationally costly.
            /// </summary>
            [Category("Torsion settings"), Description("Number of pixels of the height (radial) of the iris image used for torsion calculations. ")]
            public int TorsionImageIrisWidth { get => torsionImageIrisWidth; set => SetProperty(ref torsionImageIrisWidth, value, nameof(TorsionImageIrisWidth)); }
            private int torsionImageIrisWidth = 80;
    
            /// <summary>
            /// Magnification of the iris, in pixels per degree. Larger values will provide better 
            /// torsion resolution but also more time to process. Default is 1 pixel per degree.
            /// </summary>
            [Category("Torsion settings"), Description("Number of pixels of the width (angular) of the iris image used for torsion calculations.")]
            public double TorsionAngularResolution { get => torsionAngularResolution; set => SetProperty(ref torsionAngularResolution, value, nameof(TorsionAngularResolution)); }
            private double torsionAngularResolution = 1;
    
            /// <summary>
            /// Interpolation ratio of the crosscorrelation (how many samples per degree)
            /// for subpixel resolution. The cross correlation is calculated with 1 pixel per degree.
            /// A value of 50 seems to work well and gives a subpixel resolution will be 0.02 degrees.
            /// </summary>
            [Category("Torsion settings"), Description("Interpolation rate for the calculation of the torsion angle from the crosscorrelation peak.")]
            public int TorsionInterpolation { get => torsionInterpolation; set => SetProperty(ref torsionInterpolation, value, nameof(TorsionInterpolation)); }
            private int torsionInterpolation = 50;
    
            /// <summary>
            /// Size of the highpass filter for the iris pattern in degrees.
            /// </summary>
            [Category("Torsion settings"), Description("Size of the highpass filter for the iris pattern in degrees. Has to be evn and less than 30.")]
            public int TorsionSobelFilterSize { get => torsionSobelFilterSize; set => SetProperty(ref torsionSobelFilterSize, value, nameof(TorsionSobelFilterSize)); }
            private int torsionSobelFilterSize = 4;
    
            /// <summary>
            /// Gets or sets the maximum torsion in one direction (degrees)
            /// </summary>
            [Category("Torsion settings"), Description("Maximum torsion in one direction (degrees).")]
            public double MaxTorsion { get => maxTorsion; set => SetProperty(ref maxTorsion, value, nameof(MaxTorsion)); }
            private double maxTorsion = 25;
    
            #endregion Torsion tracking settings
        }
    }
    ```
    

# Programming new Calibration Pipeline plugins