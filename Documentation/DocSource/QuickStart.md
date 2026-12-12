# Quick Start

The example code provided in this quick start guide is for educational and demonstration purposes only. It may not represent best practices for production use.
This quick start was last updated for **UXR.QuestCamera v4.2.5**.

## Breaking Changes Notice

If you've just updated the package to v4.0.0 or later, please re-read this guide for information on breaking changes from v3.1.3, as v4 is a complete rewrite of the package.
For details regarding specific APIs, please check the reference manual.

> [!IMPORTANT]
> The `Yield()` extension used in v3 has been removed. All `IAsyncDisposable`s **MUST** be awaited (`await DisposeAsync()` or `await using`). Do not call them from a fire-and-forget coroutine.

## Setup

### Dependencies

Since this package contains a native AAR plugin, it depends on *either* [Unity's External Dependency Manager (EDM)](https://docs.unity3d.com/Packages/com.unity.external-dependency-manager@2.2/manual/get-started-with-edm.html)
or Google's now-archived [External Dependency Manager for Unity (EDM4U)](https://github.com/googlesamples/unity-jar-resolver).
You may already have one of them installed if you use Google or Firebase SDKs in your Unity project. If not, please
check their respective pages on how to install them. It's recommended to use Unity's EDM as it is actively maintained
and is based on EDM4U anyways.

### Unity Version Compatibility

This package uses some `Awaitable` methods for switching between threads for frame processing. Since `Awaitable` was only added in
Unity 6, you will have to install **com.utilities.async** by Stephen Hodgson on older versions of Unity. You can see the installation
steps here: <https://github.com/RageAgainstThePixel/com.utilities.async>

### Android Manifest Setup

> [!TIP]
> You can skip this step if you're using the Meta XR Core SDK v81 or higher by enabling the ‘Enabled Passthrough Camera Access' setting in your `OVR Manager` instance and regenerating your AndroidManifest using the SDK's tools.

Add the following to your project's `AndroidManifest.xml` file:

```xml
<uses-feature android:name="android.hardware.camera2.any" android:required="true"/>
<uses-permission android:name="horizonos.permission.HEADSET_CAMERA"/>
```

The `HEADSET_CAMERA` permission is required by Horizon OS for apps to access the headset cameras.
You must request it at runtime before using any of this package's APIs, like so:

```csharp
if (!Permission.HasUserAuthorizedPermission(QuestCameraManager.HeadsetCameraPermission))
    Permission.RequestUserPermission(QuestCameraManager.HeadsetCameraPermission);
```

> [!NOTE] 
> If you are trying to access Meta's Avatar cameras instead of passthrough cameras, you should request `QuestCameraManager.AvatarCameraPermission` (`android.permission.CAMERA`) instead and add the appropriate `uses-permission` tag to your Manifest.

### Gradle Template Setup

> [!NOTE] 
> If you're on Unity 6.7+, you can set the "Compile API Level" setting in Player Settings -> Other Settings -> Identification to Android 17 or higher and skip this step.

Since this package aims to use the latest stable version of Camera2 and core KTX, your app must be compiled against API level 37 or higher:

- Under Player -> Publishing Settings, check "Custom Main Gradle Template" and "Custom Launcher Gradle Template" if they are unchecked.
- Open the `launcherTemplate.gradle` file created in Assets -> Plugins -> Android, and change this line:
```gradle
compileSdk **APIVERSION**
```
to
```gradle
compileSdk 37
```
- Make the same change in `mainTemplate.gradle`

## Usage

### Device Support

The Passthrough Camera API is restricted to the Quest 3 family and newer devices on Horizon OS version >= 74.
Check support with [`QuestCameraManager.Support`](~/api/Uralstech.UXR.QuestCamera.QuestCameraManager.yml#Uralstech_UXR_QuestCamera_QuestCameraManager_Support).

The property returns `PCASupport.Unsupported` on all non-Android platforms *and* **confirmed** unsupported Quest devices, `PCASupport.Supported` on Android **only**
if the device is confirmed to support the API, and `PCASupport.Unknown` on Android if the Meta XR Core SDK is not included in your project.
If you do not use the Meta XR Core SDK, it's recommended to manually confirm support.

### Choosing the Camera

[`QuestCameraManager`](~/api/Uralstech.UXR.QuestCamera.QuestCameraManager.yml) allows you to access [`CameraInfo`](~/api/Uralstech.UXR.QuestCamera.CameraInfo.yml)
objects and create [`CameraDevice`](~/api/Uralstech.UXR.QuestCamera.CameraDevice.yml) objects.

The package provides a prefab which includes the script and references the built-in conversion shader. It's a persistent singleton, so add it to the first scene
it's referenced in so it can be used in any scene loaded thereafter.

`QuestCameraManager` creates a `CameraInfo` object for each camera the native plugin detects. Each `CameraInfo` then exposes the
supported resolutions, supported stream use cases, intrinsic information, and more of the physical camera device. You can get a camera associated with the left or right eye using
`QuestCameraManager.TryGetDevice(CameraInfo.CameraEye, out CameraInfo)`. Filter by `CameraInfo.CameraEye.Unknown` to get the Avatar Camera.

If the device state changes, you can force the manager to query the hardware again and update the cached `CameraInfo` list by calling `QuestCameraManager.RefreshDevices()`.

> [!NOTE]
> Even though `CameraInfo` is an `IDisposable`, `QuestCameraManager` manages the disposal of the objects returned by the above APIs.
> You can get independently managed `CameraInfo` objects using `QuestCameraManager.GetDevices()`.

### Opening the Camera

You can open a camera device using `QuestCameraManager.OpenCamera(cameraInfo)`. This method returns a `CameraDevice`.

`CameraDevice` allows you to create capture pipelines, which provide actual images from the camera.
It takes a bit for the camera device to open, so you need to wait for it using `CameraDevice.WaitForInitialization()` (Coroutine)
or `CameraDevice.WaitForInitializationAsync()` (Task).

The async task returns a boolean confirming that the camera opened successfully (`State == ResourceState.Valid`).
When using the coroutine method, check the `State` property after yielding. To get specific error reasons, check logcat or add listeners to
`CameraDevice.OnDeviceDisconnected` and `CameraDevice.OnDeviceErred`.

If the camera couldn't open, release its native resources by awaiting `CameraDevice.DisposeAsync()`.

### Creating a Capture Session

After opening a camera device, you can start a capture pipeline.

You can create two kinds of capture pipelines: continuous and on-demand. A continuous pipeline streams a sequence of frames
to Unity, each converted from YUV to RGBA. If you don't need a live feed, you can save resources by using an on-demand capture pipeline.

To create a new continuous pipeline, use `CameraDevice.CreateContinuousPipeline(resolution)`.
To create an on-demand pipeline, use `CameraDevice.CreateOnDemandPipeline(resolution)`. Supported resolutions for the camera
are exposed in `CameraInfo.SupportedResolutions` as an array of Unity's `Resolution` objects. The last value in the array is usually
the highest resolution.

These methods return [`CapturePipeline<ContinuousCaptureSession>?`](~/api/Uralstech.UXR.QuestCamera.ContinuousCaptureSession.yml) and
[`CapturePipeline<OnDemandCaptureSession>?`](~/api/Uralstech.UXR.QuestCamera.OnDemandCaptureSession.yml) objects respectively.
Each contains the session object (`CapturePipeline<T>.Session`) and a YUV-to-RGBA texture converter (`CapturePipeline<T>.Converter`).

As with `CameraDevice`, wait for the pipeline to open using `Session.WaitForInitialization()` or
`Session.WaitForInitializationAsync()`, and check `State == ResourceState.Valid` when using the coroutine method.
If the pipeline could not be started successfully, release its native resources by awaiting `CapturePipeline<T>.DisposeAsync()`.

Once started, you'll get frames from the camera in an ARGB32 `RenderTexture` accessible via `CapturePipeline<T>.Converter.Texture`.
The latest timestamp is in `Converter.CaptureTimestamp`, and you can subscribe to `Converter.OnFrameProcessed` for a callback.
For on-demand pipelines, call `Session.TryRequestCapture(out var error)` when you need a new frame.

When you're done with the pipeline, dispose of it by awaiting `CapturePipeline<T>.DisposeAsync()`.
This disposes both the converter and capture session simultaneously.

If you're also done using the `CameraDevice`, you can actually dispose of it before disposing the pipeline, as recommended by Android.

#### Capture Template

The optional `template` parameter maps directly to Android Camera2 capture templates. It provides the HAL with a baseline configuration. See the official documentation for the available values and guidance: <https://developer.android.com/reference/android/hardware/camera2/CameraDevice#TEMPLATE_PREVIEW>

Note that only a subset of all Camera2 capture templates are supported by the package.

#### Stream Use Case

The optional `streamUseCase` parameter is a Camera2 performance hint that allows the camera HAL to optimize for your workload. Check `CameraInfo.SupportedStreamUseCases` to see what the device reports. See the official documentation: <https://developer.android.com/reference/android/hardware/camera2/params/OutputConfiguration#setStreamUseCase(long)>

#### Graphics Format

The optional `textureFormat` parameter overrides the Unity `GraphicsFormat` used for the pipeline's output `RenderTexture`. If not specified, the converter defaults to an ARGB32-compatible format.

#### Accessing Raw YUV Data & Threading

If you want to handle the raw YUV data yourself, you can skip the converter entirely and create just the session using `CreateContinuousSession()` or `CreateOnDemandSession()`.

You can access the raw frame data by subscribing to the session's native proxy:

```csharp
ContinuousCaptureSession session = cameraDevice.CreateContinuousSession(resolution);
session.NativeProxy.OnFrameReady += (yBuf, ySize, uBuf, vBuf, uvSize, yRowStride, uvRowStride, uvPixelStride, ts) => 
{
    // Process raw pointers here!
};
```

> [!WARNING]
> All callbacks triggered by `NativeProxy` (including `OnFrameReady`, `OnClosed`, `OnErred`, etc.) are invoked directly on a background Kotlin/Java thread for maximum performance.

#### Aborting Captures

If you need to discard all pending and in-progress captures as fast as possible (for example, if a request hangs or the user cancels an action), you can call `CaptureSession.TryAbortCaptures(out ErrorCode errorCode)`.

> [!WARNING]
> **Capture sessions are NOT reusable after aborting.** Once you call `TryAbortCaptures()`, you must dispose of the current pipeline/session and create a new one to capture frames again.

### Releasing Resources

Make sure to dispose of all camera resources as soon as possible after you finish using them so the native camera device and
capture session are properly closed. You can also force closure synchronously, for example in `OnApplicationQuit`,
where Unity won't wait for async methods:

```csharp
Task.WaitAll(
    cameraDevice.DisposeAsync().AsTask(),
    capturePipeline.DisposeAsync().AsTask()
);

Debug.Log("Synchronously closed resources.");
```

### Using the `await using` Pattern

If you can use C#'s `await using` statement, you can simplify the entire process significantly. For example:

```csharp
public async Task TakePicture()
{
    if (!QuestCameraManager.Instance.TryGetDevice(CameraInfo.CameraEye.Left, out CameraInfo cameraInfo))
    {
        Debug.LogError("Could not get camera info!");
        return;
    }

    await using CameraDevice cameraDevice = QuestCameraManager.Instance.OpenCamera(cameraInfo);
    if (!await cameraDevice.WaitForInitializationAsync())
    {
        Debug.LogError("Could not open camera!");
        return;
    }

    Resolution resolution = cameraInfo.SupportedResolutions[^1];
    StreamUseCase useCase = cameraInfo.SupportedStreamUseCases.Contains(StreamUseCase.StillCapture)
      ? StreamUseCase.StillCapture : StreamUseCase.None;

    await using CapturePipeline<OnDemandCaptureSession>? capturePipeline = cameraDevice.CreateOnDemandPipeline(resolution, useCase);
    if (capturePipeline == null || !await capturePipeline.Session.WaitForInitializationAsync())
    {
        Debug.LogError("Could not open capture session!");
        return;
    }

    if (!capturePipeline.Session.TryRequestCapture(out var error))
    {
        Debug.LogError($"Could not capture frame! {error}");
        return;
    }

    // Wait for the converter callback
    var tcs = new TaskCompletionSource<(RenderTexture, long)>();
    void OnFrame(RenderTexture tex, long ts) => tcs.TrySetResult((tex, ts));
    capturePipeline.Converter.OnFrameProcessed += OnFrame;

    (RenderTexture texture, long timestamp) = await tcs.Task;
    capturePipeline.Converter.OnFrameProcessed -= OnFrame;

    // Process the RenderTexture here!
}
```

Note that an awaiter of `TakePicture` also has to wait for the camera device and pipeline to close.

### Vulkan-specific Capture Sessions

If your app uses the Vulkan Graphics API and Linear color space, and targets API Level 33 (Android 13) or higher, you can use
`VulkanContinuousCaptureSession` and `VulkanOnDemandCaptureSession`, in the `Uralstech.UXR.QuestCamera.Vulkan` namespace,
instead of `ContinuousCaptureSession` and `OnDemandCaptureSession`. It can improve memory usage and
performance as it uses a native rendering plugin to perform YUV-to-RGBA conversion
on the GPU without any CPU copies.

You can create them by calling `CameraDevice.CreateVulkanContinuousSession()`, like so:

```csharp
CameraDevice camera =...;
Resolution resolution =...;

// Create a Vulkan capture session with the camera at the chosen resolution.
VulkanContinuousCaptureSession session = camera.CreateVulkanContinuousSession(resolution, streamUseCase: StreamUseCase.Preview);
if (!await session.WaitForInitializationAsync())
{
    Debug.LogError("Could not open camera session!");

    // Release camera and session resources - MUST be awaited
    await session.DisposeAsync();
    await camera.DisposeAsync();
    return;
}

// Set the image texture.
_rawImage.texture = session.Texture;
```

For on-demand Vulkan sessions, create it with `camera.CreateVulkanOnDemandSession(Resolution)`
and use `await session.ProcessSingleFrameAsync()` to get a captured frame. 

### OpenGL-specific Capture Sessions

If your app uses the OpenGL Graphics API, you can use `GLESCaptureSession`, in the `Uralstech.UXR.QuestCamera.GLES` namespace,
instead of `ContinuousCaptureSession` and `OnDemandCaptureSession`. It can improve memory usage and performance as it uses low-level OpenGL shaders
for YUV-to-RGBA conversion on the GPU, without any copies.

It's also simpler to use, as it doesn't require an additional texture converter and provides a read-only `Texture` property (a `Texture2D`) that stores the camera images.

You can create them by calling `CameraDevice.CreateGLESSessionAsync()`, like so:

```csharp
CameraDevice camera =...;
Resolution resolution =...;

// Create a GLES capture session with the camera at the chosen resolution.
GLESCaptureSession session = await camera.CreateGLESSessionAsync(resolution, streamUseCase: StreamUseCase.Preview);
if (!await session.WaitForInitializationAsync())
{
    Debug.LogError("Could not open camera session!");

    // Release camera and session resources - MUST be awaited
    await session.DisposeAsync();
    await camera.DisposeAsync();
    return;
}

// Start continuous processing
session.StartContinuousProcessing();

// Set the image texture.
_rawImage.texture = session.Texture;
```

For on-demand capture, use `await session.ProcessSingleFrameAsync()` instead of `StartContinuousProcessing()`.

## Camera2 Interface

With UXR.QuestCamera v4.1.0, you can now modify the capture requests made by all session types, get all available CameraCharacteristics keys and values from `CameraInfo`,
and listen for capture callbacks for all capture requests! A lot of the APIs that enable this are quite similar to their native Camera2 counterparts, so use them only if
you're familiar with the Camera2 API.

### Get CameraCharacteristics Metadata

By default, `CameraInfo` only exposes a guaranteed subset of the metadata exposed in the wrapped native CameraCharacteristics object. You can access additional metadata through the [`TryGet`](~/api/Uralstech.UXR.QuestCamera.CameraMetadata.yml#Uralstech_UXR_QuestCamera_CameraMetadata_TryGet__1_System_String___0__) method:

```csharp
if (cameraInfo.TryGet("CONTROL_AE_AVAILABLE_TARGET_FPS_RANGES", out CameraMetadata.IntRange[] supportedFpsRanges))
{
    Debug.Log($"Supported FPS ranges: {string.Join(',', (IEnumerable<CameraMetadata.IntRange>)supportedFpsRanges)}");
}
```

There are some helper methods in [`CameraInfo`](~/api/Uralstech.UXR.QuestCamera.CameraInfo.yml) and its parent [`CameraMetadata`](~/api/Uralstech.UXR.QuestCamera.CameraMetadata.yml) to help you with the keys used to access data.

### Modify Capture Requests

Immediately after you create a session, add a listener to [`session.NativeProxy.ModifyRequestBuilder`](~/api/Uralstech.UXR.QuestCamera.CaptureSessionBase-1.ProxyBase.yml#Uralstech_UXR_QuestCamera_CaptureSessionBase_1_ProxyBase_ModifyRequestBuilder). This will be called on a JNI thread, so don't use any Unity APIs here.
The events gives you the CaptureRequest Builder and a boolean flag for if the request being built is a repeating or on-demand request. Please see the reference manual for all methods available in
[`CaptureRequest.Builder`](~/api/Uralstech.UXR.QuestCamera.CaptureRequest.Builder.yml).

This example sets the framerate for a repeating request:
```csharp
session.NativeProxy.ModifyRequestBuilder += static (builder, isRepeatingRequest) =>
{
    if (isRepeatingRequest)
        builder.Set("CONTROL_AE_TARGET_FPS_RANGE", new CameraMetadata.IntRange(15, 15));
};
```

### Register Capture Callbacks

Callback events for capture sessions are exclusive to the session's [`NativeProxy`](~/api/Uralstech.UXR.QuestCamera.CaptureSessionBase-1.ProxyBase.yml) and called from a JNI thread. They are not invoked by default due to their performance impact
for repeating capture requests. To tell the session to invoke them, add a **single listener** to [`session.NativeProxy.ShouldRegisterCaptureEvents`](~/api/Uralstech.UXR.QuestCamera.CaptureSessionBase-1.ProxyBase.yml#Uralstech_UXR_QuestCamera_CaptureSessionBase_1_ProxyBase_ShouldRegisterCaptureEvents) immediately after creating
the session, which will return `true` or `false` for capture requests that you want callbacks from. Similar to `ModifyRequestBuilder`, it gives you the [`CaptureRequest`](~/api/Uralstech.UXR.QuestCamera.CaptureRequest.yml) and
a bool for if it's a repeating request. Now you can actually register listeners to the capture callbacks:

```csharp
_pipeline.NativeProxy.ShouldRegisterCaptureEvents += static (request, isRepeatingRequest) => true;

_pipeline.NativeProxy.OnCaptureCompleted += static (request, result) => Debug.Log($"Capture completed, frame: {result.GetFrameNumber()}");
_pipeline.NativeProxy.OnCaptureFailed += static (request, failure) => Debug.Log($"Capture failed: {failure.Reason}");

_pipeline.NativeProxy.OnCaptureSequenceCompleted += static (sequenceId, frameNumber) => Debug.Log("Sequence completed.");
_pipeline.NativeProxy.OnCaptureSequenceAborted += static (sequenceId) => Debug.Log("Sequence aborted.");
```

You can obtain the sequence ID of a capture request by listening to [`session.OnSessionRequestSetWithId`](~/api/Uralstech.UXR.QuestCamera.CaptureSessionBase-1.ProxyBase.yml#Uralstech_UXR_QuestCamera_CaptureSessionBase_1_ProxyBase_OnRequestSetWithId) for repeating requests and GLES sessions
and [`OnDemandCaptureSession.RequestCapture(CaptureTemplate)`](~/api/Uralstech.UXR.QuestCamera.OnDemandCaptureSession.yml#Uralstech_UXR_QuestCamera_OnDemandCaptureSession_RequestCapture_Uralstech_UXR_QuestCamera_CaptureTemplate_)'s `RequestStatus.SequenceId` for on-demand requests.

### Example: Get Dynamic Capture Metadata

This sample shows how you can get the dynamic capture metadata that was added in Meta's Unity SDK v209:

```csharp
CameraDevice _device = ...

// This example uses Vulkan sessions, but this will work with any session type.
VulkanContinuousCaptureSession _pipeline = _device.CreateVulkanContinuousSession(res, streamUseCase: StreamUseCase.Preview);

// Enable capture events as this is a relatively expensive operation
_pipeline.NativeProxy.ShouldRegisterCaptureEvents += static (request, isRepeatingRequest) => true;
_pipeline.NativeProxy.OnCaptureCompleted += static (request, result) =>
{
    // if (!result.TryGet("LENS_FOCUS_DISTANCE", out float focusDistance)) // not supported on the quest 3?
    //     Debug.Log("LENS_FOCUS_DISTANCE not available");
    if (!result.TryGet("SENSOR_EXPOSURE_TIME", out long exposureTime))
        Debug.Log("SENSOR_EXPOSURE_TIME not available");
    if (!result.TryGet("SENSOR_SENSITIVITY", out int sensitivity))
        Debug.Log("SENSOR_SENSITIVITY not available");
    if (!result.TryGet("LENS_FOCAL_LENGTH", out float focalLength))
        Debug.Log("LENS_FOCAL_LENGTH not available");
    
    Debug.Log($"Capture completed, frame: {result.GetFrameNumber()}, " +
              // $"lens focus distance: {focusDistance}, " +
              $"sensor exposure time: {exposureTime}, " +
              $"sensor sensitivity: {sensitivity}, " +
              $"lens focal length: {focalLength}");
};
```

## Example Script

```csharp
using UnityEngine;
using UnityEngine.Android;
using UnityEngine.UI;
using Uralstech.UXR.QuestCamera;

public class CameraTest : MonoBehaviour
{
    [SerializeField] private RawImage _rawImage;

    private CameraDevice _camera;
    private CapturePipeline<ContinuousCaptureSession> _pipeline;

    private async void Start()
    {
        // Check if the current device is supported.
        if (QuestCameraManager.Support == PCASupport.Unsupported)
        {
            Debug.LogError("Runtime does not support the Passthrough Camera API!");
            return;
        }

        // Check for permission.
        if (!Permission.HasUserAuthorizedPermission(QuestCameraManager.HeadsetCameraPermission))
        {
            Permission.RequestUserPermission(QuestCameraManager.HeadsetCameraPermission);
            return;
        }

        // Get a camera device.
        if (!QuestCameraManager.Instance.TryGetDevice(CameraInfo.CameraEye.Left, out CameraInfo currentCamera))
        {
            Debug.LogError("No camera available!");
            return;
        }

        // Choose the highest resolution.
        Resolution highestResolution = currentCamera.SupportedResolutions[^1];

        // Open the camera.
        _camera = QuestCameraManager.Instance.OpenCamera(currentCamera);
        if (!await _camera.WaitForInitializationAsync())
        {
            Debug.LogError("Could not open camera!");
            await _camera.DisposeAsync();
            return;
        }

        // Create a capture pipeline with StreamUseCase for best performance
        StreamUseCase useCase = System.Array.Exists(currentCamera.SupportedStreamUseCases, u => u == StreamUseCase.Preview)
          ? StreamUseCase.Preview : StreamUseCase.None;

        _pipeline = _camera.CreateContinuousPipeline(highestResolution, CaptureTemplate.Preview, useCase);
        if (_pipeline == null || !await _pipeline.Session.WaitForInitializationAsync())
        {
            Debug.LogError("Could not create pipeline!");
            
            if (_pipeline != null)
                await _pipeline.DisposeAsync();

            await _camera.DisposeAsync();
            return;
        }

        // Set the image texture.
        _rawImage.texture = _pipeline.Converter.Texture;
        
        // Dispose later with:
        // await _camera.DisposeAsync();
        // await _pipeline.DisposeAsync();
    }
}
```

## Sample - Digit Recognition with Unity Sentis

The package contains a Computer Vision sample that uses an MNIST trained model to recognize handwritten digits, through the Camera API.

### Package Dependencies

This sample requires the Unity Sentis (formerly known as Unity Inference Engine (formerly known as Unity Sentis)) package (`com.unity.ai.inference`) and was built with version 2.6.1 of the package.

This sample also uses the old input system. There is no code that references it, but you will have to change the UI input module in the scenes.

## Known Issues

### YUV Conversion Accuracy

OpenGL's `EXT_YUV_target`[<sup>[1]</sup>](#yuvconversionaccuracy_ref1) and Vulkan's `VK_KHR_sampler_ycbcr_conversion`[<sup>[2]</sup>](#yuvconversionaccuracy_ref2) may produce non-linear R'G'B'
values when sampling YUV images. Starting with UXR.QuestCamera v4.2.1, the package's Vulkan capture sessions use the SMPTE 170M[<sup>[3]</sup>](#yuvconversionaccuracy_ref3) inverse transfer
function to convert sampled colors to linear RGB. The included compute-shader-based converter and OpenGL session currently assume full-range BT.601 YUV data and treat sampled colors as
if they are in gamma space.

<a id="yuvconversionaccuracy_ref1"></a> <sup>[1]</sup> <https://registry.khronos.org/OpenGL/extensions/EXT/EXT_YUV_target.txt> (Issues, 9. Should sampling return samples converted in to linear space or raw samples?)<br/>
<a id="yuvconversionaccuracy_ref2"></a> <sup>[2]</sup> <https://github.com/KhronosGroup/Vulkan-Docs/issues/2356><br/>
<a id="yuvconversionaccuracy_ref3"></a> <sup>[3]</sup> <https://developer.android.com/reference/android/hardware/DataSpace#TRANSFER_SMPTE_170M>