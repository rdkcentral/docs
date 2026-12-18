# Firebolt Media 9 — Client API Definition

**Document version:** 0.6

**Status:** Draft

## 1. Purpose

Firebolt Media 9 retains the Firebolt Media 8 client API. It adds video texturing for applications that need it, playback-quality measurements, playback identification, persistent-license updates and batch decryption control. It also adds audio presentation delay to help compensate for delayed display when using video textures.

Section 2 lists the changes from Firebolt Media 8. Section 3 summarizes the retained Firebolt Media 8 API. Section 4 summarizes playback behavior and labels each point where Firebolt Media 9 differs from Firebolt Media 8. Sections 5–9 define the Firebolt Media 9 additions and changes in detail.

C++ declarations retain the existing namespace:

```cpp
namespace firebolt::rialto
{
}
```

The declaration excerpts below show members of the named interfaces. Parameter types and names follow the client headers. The detailed additions state their time units explicitly.

## 2. Deltas from Firebolt Media 8

Firebolt Media 9 adds the following API features and behavior:

- **Video texturing.** Adds an optional pipeline output type for applications that need video as GL textures or Vulkan images. Applications select this output through typed capture objects and pipeline attachment. Video-plane output and `setVideoWindow()` remain supported. See §5.
- **Pipeline setup.** After `allSourcesAttached()`, the server prepares every pipeline and drives it to `PAUSED`. In Firebolt Media 8 the first `pause()` or `play()` starts the preparation. Media requests start after `PAUSED`. See §4.1 and §4.3.
- **Media metrics.** Adds `setMetricSubscription()`, `notifyMetric()` and `notifyEventsMissed()` for selecting measurements, receiving observations and detecting lost notifications. Removes `AUDIO_FRAME_DROP` and reserves value 2. `AUDIO_GAP` reports missing rendered audio. See §§6.1–6.4.
- **Video frame counters.** Adds `getFrameCounters()` with rendered, dropped and corrupted frame counts. The existing `getStats()` remains supported. See §6.5.
- **Playback identification.** Adds `setPlaybackSessionId()` to associate measurements with an application-provided playback UUID. See §6.7.
- **Decode-error reporting deprecation.** Deprecates `setReportDecodeErrors()` in favor of selecting decode-error metrics. The existing operation retains its behavior. See §6.6.
- **Persistent-license restore.** Defines results for the existing `loadSession(keySessionId, cdmKeySessionId)` operation, which restores a persistent session from its saved identifier, and adds `SESSION_NOT_FOUND`. See §7.2.
- **Persistent-license removal.** Adds `onLicenseRelease()` and defines the release-message and acknowledgement workflow using `removeKeySession()` and `updateSession()`. See §7.3.
- **License-renewal URL.** Adds URL parameter to `onLicenseRenewal()` for consistency with OCDM behavior and other license callbacks. The old signature is retained for backward compatibility.
- **Key-status values.** Adds `OUTPUT_DOWNSCALED` and `USABLE_IN_FUTURE`, and reports downscaled output using its dedicated status. See §7.4.
- **Batch decryption control.** Adds pipeline-level `setBatchDecryption()`, disabled by default. See §8.
- **Audio presentation delay.** Adds signed pipeline-level `setAudioDelay()` and `getAudioDelay()` to help compensate for delayed display when using video textures. See §9.

## 3. Firebolt Media 8 API overview

### 3.1 Create playback and describe media

`IMediaPipelineFactory::createFactory()` obtains a factory. Its `createMediaPipeline()` creates a pipeline using an `IMediaPipelineClient` callback object and `VideoRequirements`.

`VideoRequirements::maxWidth` and `maxHeight` describe the maximum video dimensions needed by the application.

| Application task | Interface or operation |
|---|---|
| Prepare playback | `IMediaPipeline::load()` |
| Describe audio, video or subtitles | `MediaSource`, `MediaSourceAV`, `MediaSourceAudio`, `MediaSourceVideo`, `MediaSourceVideoDolbyVision`, `MediaSourceSubtitle` |
| Attach or remove a source | `attachSource()`, `removeSource()` |
| Finish attaching the source set | `allSourcesAttached()` |
| Switch the audio source | `switchSource()` |
| Retrieve the callback object | `getClient()` |

Source descriptions carry the media type, MIME type, configuration and encryption information. Audio configuration includes channel count, sample rate and codec data. Source identifiers returned through successful attachment identify the sources in later calls and callbacks.

### 3.2 Supply media and control playback

| Application task | `IMediaPipeline` operations |
|---|---|
| Supply requested media | `addSegment()`, then `haveData()` |
| Start, pause or stop | `play()`, `pause()`, `stop()` |
| Set playback speed | `setPlaybackRate()` |
| Seek or read position | `setPosition()`, `getPosition()` |
| Read duration | `getDuration()` |
| Flush one source | `flush()` |
| Set a source's starting position | `setSourcePosition()` |
| Display a prepared video frame | `renderFrame()` |
| Read queued frames | `getQueuedFrames()` |
| Control buffering | `setBufferingLimit()`, `getBufferingLimit()`, `setUseBuffering()`, `getUseBuffering()` |

Applications provide media using `MediaSegment`, `MediaSegmentAudio` and `MediaSegmentVideo`. Segments describe the source, timing, media bytes and any encryption information needed for that sample.

### 3.3 Control audio, video and subtitles

| Application task | `IMediaPipeline` operations |
|---|---|
| Position video-plane output | `setVideoWindow()` |
| Change or read volume | `setVolume()`, `getVolume()` |
| Mute or unmute a source | `setMute()`, `getMute()` |
| Select a text track | `setTextTrackIdentifier()`, `getTextTrackIdentifier()` |
| Adjust subtitle timing | `setSubtitleOffset()` |
| Control immediate output | `setImmediateOutput()`, `getImmediateOutput()` |
| Select low-latency behavior | `setLowLatency()` |
| Control synchronization | `setSync()`, `getSync()`, `setSyncOff()`, `setStreamSyncMode()`, `getStreamSyncMode()` |
| Describe an audio gap | `processAudioGap()` |

`setVolume()` accepts a level from `0.0` to `1.0`, an optional transition duration in milliseconds and an easing type. `setMute()` addresses a source by its identifier.

### 3.4 Handle playback callbacks

Applications supply an `IMediaPipelineClient` object.

| Information or request | Callbacks |
|---|---|
| Timing and video size | `notifyDuration()`, `notifyPosition()`, `notifyNativeSize()` |
| Network and playback state | `notifyNetworkState()`, `notifyPlaybackState()`, `notifyPlaybackInfo()` |
| Audio/video data availability | `notifyAudioData()`, `notifyVideoData()` |
| Requests for media | `notifyNeedMediaData()`, `notifyCancelNeedMediaData()` |
| Existing quality and error information | `notifyQos()`, `notifyBufferUnderflow()`, `notifyFirstFrameReceived()`, `notifyPlaybackError()` |
| Source-flush completion | `notifySourceFlushed()` |

Duration and position use nanoseconds. `kDurationUnknown` identifies an unknown duration; `kDurationUnending` identifies an unending stream. `notifyFirstFrameReceived()` reports receipt of the first frame. Applications use it according to that meaning rather than as proof of display.

### 3.5 Play Web Audio

`IWebAudioPlayerFactory::createFactory()` obtains a factory. `createWebAudioPlayer()` takes an `IWebAudioPlayerClient`, audio MIME type, priority and `WebAudioConfig`. The Firebolt Media 8 format is raw PCM audio (`audio/x-raw`).

| Application task | `IWebAudioPlayer` operations |
|---|---|
| Start or pause audio | `play()`, `pause()` |
| Find preferred and maximum write sizes | `getDeviceInfo()` |
| Check available space | `getBufferAvailable()` |
| Supply audio frames | `writeBuffer()` |
| Read the number of frames waiting to play | `getBufferDelay()` |
| Signal that no more audio will be supplied | `setEos()` |
| Control volume | `setVolume()`, `getVolume()` |
| Retrieve the callback object | `getClient()` |

Use `getDeviceInfo()` to determine whether audio can be supplied before `play()`. Write no more frames than the available space. `IWebAudioPlayerClient::notifyState()` reports `WebAudioPlayerState` changes.

Priority `1` is the most important. On a platform that can mix only a limited number of players, lower-priority players beyond that limit may accept data while their audio is discarded.

### 3.6 Manage protected media

`IMediaKeysFactory::createFactory()` obtains a factory. `createMediaKeys(keySystem)` creates an `IMediaKeys` object for the selected key system.

| Application task | `IMediaKeys` operations |
|---|---|
| Create a key session | `createKeySession()` |
| Request a license | `generateRequest()` |
| Supply a license response | `updateSession()` |
| Restore a session from its saved CDM key session identifier | `loadSession(keySessionId, cdmKeySessionId)` |
| Select or test a key | `selectKeyId()`, `containsKey()` |
| Supply a DRM header | `setDrmHeader()` |
| Close, remove or release a session handle | `closeKeySession()`, `removeKeySession()`, `releaseKeySession()` |
| Read a persistent identifier | `getCdmKeySessionId()` |
| Read diagnostics or system data | `getLastDrmError()`, `getDrmTime()`, `getMetricSystemData()` |
| Read storage hashes and session limits | `getDrmStoreHash()`, `getKeyStoreHash()`, `getLdlSessionsLimit()` |
| Clear DRM or key storage | `deleteDrmStore()`, `deleteKeyStore()` |

`IMediaKeysClient` receives `onLicenseRequest()`, `onLicenseRenewal()` (with URL) and `onKeyStatusesChanged()`.

`KeySessionType` provides `TEMPORARY`, `PERSISTENT_LICENCE` and `PERSISTENT_RELEASE_MESSAGE`.

### 3.7 Query capabilities

Obtain each factory with its `createFactory()` operation. Use `createMediaPipelineCapabilities()`, `getMediaKeysCapabilities()` or `createMediaCapabilities()` to obtain the corresponding query interface.

| Factory and interface | Application queries |
|---|---|
| `IMediaPipelineCapabilitiesFactory`, `IMediaPipelineCapabilities` | `getSupportedMimeTypes()`, `isMimeTypeSupported()`, `getSupportedProperties()`, `isVideoMaster()` |
| `IMediaKeysCapabilitiesFactory`, `IMediaKeysCapabilities` | `getSupportedKeySystems()`, `supportsKeySystem()`, `getSupportedKeySystemVersion()`, `isServerCertificateSupported()`, `getSupportedRobustnessLevels()` |
| `IMediaCapabilitiesFactory`, `IMediaCapabilities` | `getSupportedAudioCapabilities()`, `getSupportedVideoCapabilities()` |

### 3.8 Observe application state and receive logs

`IControlFactory::createFactory()` and `createControl()` provide `IControl`. `registerClient()` registers an `IControlClient` and returns the current `ApplicationState`: `UNKNOWN`, `RUNNING` or `INACTIVE`. Later changes arrive through `notifyApplicationState()`.

`IClientLogControlFactory::createFactory()` and `createClientLogControl()` provide log control. `registerLogHandler()` registers an `IClientLogHandler`; its `log()` callback receives the level, source location, function and message. These interfaces retain Firebolt Media 8 behavior.

## 4. Playback and media delivery

### 4.1 Normal setup

Steps 1 to 5 are the same in Firebolt Media 8 and Firebolt Media 9.

1. Create the pipeline callback object and factory.
2. Create a pipeline with the required maximum video dimensions. Check the returned pointer.
3. Call `load()` and check its result.
4. Attach the audio, video and subtitle sources needed for playback. Save their source identifiers.
5. Call `allSourcesAttached()` and check its result.

`allSourcesAttached()` succeeds once per pipeline object. Repeating `load()` does not allow a second successful source-set setup. Create a new pipeline when a new source set is required.

**Firebolt Media 8 (existing behavior).** The application starts the preparation. Setup completes asynchronously.

6. Call `pause()` to prepare playback, or `play()` to start it. The first `pause()` or `play()` starts source setup.
7. The server reports `IDLE` when source setup is complete, and starts media requests. It reports `PAUSED` after the first media is prerolled. Handle the state and media-data callbacks.

**Firebolt Media 9 (this document).** The server prepares the pipeline. The application waits for the notifications.

6. Do not call `pause()` or `play()` to start setup. After `allSourcesAttached()` returns `true`, the server completes source setup and tries to drive the pipeline to `PAUSED`.
7. The server reports `IDLE` when source setup is complete. It then reports `PAUSED`, or `FAILURE` if setup fails. Handle both callbacks, so that the application does not wait for `PAUSED` indefinitely. After `FAILURE`, destroy the pipeline. Media requests start after `PAUSED`. Handle the media-data callbacks.
8. Call `play()` after `PAUSED` to start playback.

**Early `pause()` and `play()` (Firebolt Media 9).** An application written for Firebolt Media 8 can call `pause()` or `play()` directly after `allSourcesAttached()`, including back to back. It does not need to wait for `IDLE` or `PAUSED`, and it does not need to retry. The server runs these commands in the order received, and each one sets the target state:

- `pause()` sets the target to `PAUSED`, which is also the server's own target. If the pipeline is already in `PAUSED` with the target `PLAYING` because of an earlier `play()`, `pause()` resets the target to `PAUSED` without a state change. If the target is already `PAUSED`, `pause()` has no effect.
- `play()` requests `PLAYING`. The pipeline passes through `PAUSED`, and the server reports `PAUSED` before `PLAYING`.
- The last command received sets the target state. `pause()` followed by `play()` ends in `PLAYING`.
- Media requests start after `PAUSED` in every case. In Firebolt Media 8 they start at `IDLE`. An application must not expect a media request before `PAUSED`.
- `renderFrame()` returns `false` until the pipeline has received its first video frame, because the initial `PAUSED` now comes before any media. An application written for Firebolt Media 8 that calls `renderFrame()` right after the initial `PAUSED` receives `false`. It waits for `notifyFirstFrameReceived()` for the video source and calls `renderFrame()` again. After a seek, `PAUSED` means that the new position is prerolled, and `renderFrame()` works as in Firebolt Media 8.

In a capture pipeline, `play()` returns `false` until the capture pool is configured. The application receives `PAUSED` only after that (see §5.3). If `play()` returns `false` because the pool is not configured, the application calls it again after `PAUSED`. A `play()` call that returns `true` needs no retry. Capture is new in Firebolt Media 9, so no Firebolt Media 8 application is affected. Section 4.3 labels the `IDLE` and `PAUSED` descriptions for each version.

### 4.2 Respond to media requests

For each `notifyNeedMediaData()` request:

1. Use its `sourceId` and `needDataRequestId` to identify the requested data.
2. Call `addSegment()` for each sample being supplied, within the requested limits.
3. Call `haveData()` with the same request identifier and the appropriate `MediaSourceStatus`.

If `addSegment()` returns `NO_SPACE`, retain the unaccepted sample and call `haveData()` for the samples already accepted. Retry the retained sample when the next data request arrives.

`MediaSourceStatus::EOS` marks the end of that source. Handle `notifyCancelNeedMediaData()` by cancelling outstanding work for the identified source.

### 4.3 Public playback states

| `PlaybackState` | Application meaning |
|---|---|
| `UNKNOWN` | Setup has not yet produced a public playback-state notification. |
| `IDLE` | Source setup is complete. Firebolt Media 8: the first `pause()` or `play()` started setup, and media requests have started. Firebolt Media 9: the server started setup, and next reports `PAUSED`, or `FAILURE` if setup fails. |
| `PAUSED` | Playback is paused. On the initial transition, Firebolt Media 8 reports `PAUSED` after the first media is prerolled. Firebolt Media 9 reports it when the decoder and sink are ready, before any media is requested. This depends on setup succeeding: if setup fails, the application receives `FAILURE` and no initial `PAUSED`. After a seek, both versions report `PAUSED` when the new position is prerolled. |
| `PLAYING` | Playback is running. |
| `SEEKING` | A seek is in progress. |
| `SEEK_DONE` | The flushing seek call succeeded; preparation of the new media follows. |
| `END_OF_STREAM` | Playback reached the end of the stream. |
| `STOPPED` | Playback has stopped. |
| `FAILURE` | The pipeline has failed. In Firebolt Media 9, `FAILURE` can replace the initial `PAUSED` after `allSourcesAttached()` returns `true`. Capture setup is one cause (§5.3). The application destroys the pipeline. |

Use `notifyPlaybackState()` to follow state changes. `setPosition()` seeks and clears queued media and outstanding requests. After `SEEK_DONE`, playback prepares the new position and returns to `PAUSED`, then to `PLAYING` if playback was running.

`flush(sourceId, ...)` clears one source while preserving playback state. Use `notifySourceFlushed(sourceId)` to observe its completion. `setSourcePosition()` also addresses one source and preserves playback state.

### 4.4 Results and completion

A successful call must be read according to that operation's contract. Playback commands can complete asynchronously; their acceptance alone does not show that the requested state or playback rate has taken effect.

## 5. Video texturing through frame capture

### 5.1 Output model

Applications that need video texturing use the frame-capture API to receive a pipeline's video as GL textures or Vulkan images. The application can then use those resources in its own graphics and display them.

This is an additional pipeline output type. Pipelines using video-plane output retain their existing behavior and `setVideoWindow()` control. When an application attaches a capture, that pipeline delivers video through the capture rather than the video plane.

Each pipeline supports one video source and one capture. Each capture is attached to one pipeline for its lifetime and cannot be reused with another pipeline. Separate pipelines can provide one capture output and one video-plane output.

Capture supports clear content and 8-bit standard-dynamic-range output. Higher-bit-depth sources are reduced to 8-bit output by the capture path.

### 5.2 Create a typed capture

`IVideoFrameCaptureFactory` provides:

```cpp
static std::shared_ptr<IVideoFrameCaptureFactory> createFactory();

virtual std::shared_ptr<IGLVideoFrameCapture>
    createGLVideoFrameCapture(EGLDisplay eglDisplay, EGLContext eglContext) = 0;

virtual std::shared_ptr<IVulkanVideoFrameCapture>
    createVulkanVideoFrameCapture(VkPhysicalDevice physicalDevice, VkDevice device,
                                 VkQueue queue, VkImageLayout requiredImageLayout) = 0;
```

Check the factory and capture pointers before use. Creation returns null when capture is unavailable or creation fails.

The graphics API is fixed at creation. `IVideoFrameCapture::apiType()` returns `GraphicsAPIType::GL` or `GraphicsAPIType::VULKAN`. A GL capture returns GL frames; a Vulkan capture returns Vulkan frames.

Keep the supplied EGL display and contexts sharing the supplied graphics resources, or the Vulkan device and queue, valid until all frames have been released and the capture has been destroyed.

### 5.3 Attach and configure capture

`IMediaPipeline` adds:

```cpp
virtual bool attachVideoFrameCapture(
    const std::shared_ptr<IVideoFrameCapture> &videoFrameCapture);
```

Application setup order:

1. Create the pipeline and call `load()` successfully.
2. Create the capture for the application's graphics resources.
3. Attach the capture before `allSourcesAttached()`.
4. Attach a clear video source. Source attachment may occur before or after capture attachment.
5. Call `allSourcesAttached()` and check its result.
6. Wait for `PAUSED` or `FAILURE`. Capture setup can still fail after `allSourcesAttached()` returns `true`, and then the application receives `FAILURE` and not `PAUSED`. On `PAUSED`, query capture capabilities and call `play()` to start playback. On `FAILURE`, destroy the pipeline and the capture.

`attachVideoFrameCapture()` returns `false` in every state except UNKNOWN (loaded) before `allSourcesAttached()`. It also returns `false` for a null or unsuitable capture, when a capture is already attached, when the capture was attached to any pipeline before, or when the feature is unsupported. The pipeline retains a reference to the attached capture until pipeline destruction.

With a capture attached, `allSourcesAttached()` returns `false` for these early checks: an encrypted video source, no SoC support for capture, insufficient capacity, or a video-sink override. It does not wait for the capture hardware.

An early rejection does not use up the one successful call. The pipeline stays in UNKNOWN (loaded), the capture stays attached, and no playback state is reported. The application can call `allSourcesAttached()` again on the same pipeline and the same capture. A retry helps when the cause is temporary, for example insufficient capacity. It cannot succeed while the SoC lacks capture support or a video-sink override is set.

Checks that need the hardware run when the pipeline reaches `PAUSED`, where the capture pool is created. The server completes them before it sends `PAUSED` to the client. A failure after the early checks is reported as `FAILURE`. It is terminal. `allSourcesAttached()` cannot be called again, and the capture cannot be reused, so the application creates a new pipeline and a new capture.

There is no detach operation. To switch to video-plane output, the application creates a new pipeline without a capture and uses `setVideoWindow()`.

After an accepted `allSourcesAttached()` call, `PAUSED` is the normal path: every pipeline, with or without a capture, is driven to `PAUSED`. This differs from Firebolt Media 8, where preparation starts with the first `pause()` or `play()`.

**Readiness at `PAUSED`.** In a capture pipeline, the server creates the pool before it sends `PAUSED`, and the client library fetches the pool metadata before it forwards `PAUSED` to the application. If pool creation or the metadata fetch fails, the application receives `FAILURE` and not `PAUSED`. Two conditions gate the capture operations:

- `getCapabilities()` is ready when the application receives the initial `notifyPlaybackState(PAUSED)` callback. Before the callback, the client library returns `SESSION_NOT_READY` without a server call.
- `play()` is ready when the server has configured the pool. Until then, the server returns `false`. The pool exists a short time before the application receives `PAUSED`, so a call that arrives in that window succeeds.
- `renderFrame()` needs the configured pool and the first video frame. It returns `false` until both exist. A configured pool does not mean that a frame exists, so `renderFrame()` can return `false` after `play()` has succeeded. The application waits for `notifyFirstFrameReceived()` for the video source and calls `renderFrame()` again (§4.1).
- The application SHOULD still wait for `PAUSED` before it relies on capture operations.

Later `PAUSED` notifications, for example after a seek, do not change the pool.

In a capture pipeline, `play()` and `renderFrame()` return `false` until the capture pool is configured, which happens before the application receives the initial `PAUSED`. `renderFrame()` advances the decoder by one frame. With a capture attached, it makes that frame available for capture. The name is retained. Pool readiness does not mean that a frame exists: `renderFrame()` also returns `false` until the pipeline has received its first video frame (§4.1). After the initial `PAUSED`, the application waits for `notifyFirstFrameReceived()` for the video source and then calls `renderFrame()` again. The request is not queued.

`setVideoWindow()` returns `false` while capture is attached. Use application graphics to position capture output.

`stop()`, `FAILURE` or pipeline destruction ends delivery. After that, `acquireCurrentFrame()` returns a null frame. Late releases are still accepted.

A capture cannot be attached to another pipeline, even after the first pipeline stops or is destroyed. Frames already acquired remain valid across stop, failure and pipeline destruction while the application retains them.

### 5.4 Query capabilities

The typed capture interfaces provide:

```cpp
virtual VideoFrameCaptureStatus getCapabilities(GLVideoFrameCaptureCaps &out) const = 0;
```

```cpp
virtual VideoFrameCaptureStatus getCapabilities(VulkanVideoFrameCaptureCaps &out) const = 0;
```

The first declaration belongs to `IGLVideoFrameCapture`; the second belongs to `IVulkanVideoFrameCapture`. The return value carries the query result. Use the capability data after a successful query.

Query after the application receives the initial `PAUSED` with the capture attached. The `PAUSED` callback guarantees that the pool exists (§5.3). Before it, the query returns `SESSION_NOT_READY` without a server call.

```cpp
struct VideoFrameCaptureCaps
{
    uint32_t size{sizeof(VideoFrameCaptureCaps)};
    uint32_t maxConcurrentFrames;
    uint32_t reserved_0;
};

struct GLVideoFrameCaptureCaps
{
    uint32_t size{sizeof(GLVideoFrameCaptureCaps)};
    VideoFrameCaptureCaps common;
    uint32_t reserved_0;
    uint32_t reserved_1;
};

struct VulkanVideoFrameCaptureCaps
{
    uint32_t size{sizeof(VulkanVideoFrameCaptureCaps)};
    VideoFrameCaptureCaps common;
    std::vector<VkFormat> supportedFormats;
    uint32_t reserved_0;
};
```

| Field | Meaning |
|---|---|
| `size` | Structure size used by the query. |
| `maxConcurrentFrames` | Admitted retained-frame count N for simultaneously retained frames. Rialto selects N within the range the HAL reports and passes N to the HAL pool creation. |
| `supportedFormats` | Vulkan formats supported by the capture. |
| `reserved_0`, `reserved_1` | Reserved fields; set to zero. |

`VideoFrameCaptureStatus` retains this declaration order:

```cpp
enum class VideoFrameCaptureStatus : uint32_t
{
    OK,
    NO_NEW_FRAME,
    NO_FRAME,
    UNSUPPORTED,
    INVALID_ARGUMENT,
    NO_RESOURCES,
    FATAL_ERROR,
    SESSION_NOT_READY
};
```

`acquireCurrentFrame()` exposes its ordinary results through `changed` and `frame`, as described next; it does not return this status enum.

### 5.5 Acquire the current frame

```cpp
struct GLFrameAcquisition
{
    bool changed;
    std::shared_ptr<IGLVideoFrame> frame;
};

struct VulkanFrameAcquisition
{
    bool changed;
    std::shared_ptr<IVulkanVideoFrame> frame;
};
```

`IGLVideoFrameCapture::acquireCurrentFrame()` returns `GLFrameAcquisition`. `IVulkanVideoFrameCapture::acquireCurrentFrame()` returns `VulkanFrameAcquisition`.

Each call observes the current frame selected for presentation by the platform video output. It uses the same timing as video-plane presentation and does not wait for decoding or presentation of another frame.

| Result | `changed` | `frame` | Application action |
|---|---|---|---|
| Newly selected frame | `true` | New shared frame object | Update graphics resources and retain the frame through graphics completion. |
| Same selection as before | `false` | Current shared frame object | Continue using the current frame; retain it for any new graphics work. |
| No current selection | `false` | Null | Wait for a later acquisition; retain older frames only for work still using them. |

A distinct selection is returned with `changed == true` at most once. Repeated unchanged acquisitions share the same frame object. If the application acquires more slowly than video advances, intermediate frames are skipped.

For GL, call acquisition with a context sharing the configured graphics resources current on the calling thread. For Vulkan, keep the configured device valid.

### 5.6 Read frame properties

All frames provide these `IVideoFrame` members:

```cpp
virtual uint32_t frameIndex() const = 0;
virtual uint32_t numResources() const = 0;
virtual GraphicsTextureLayout layout() const = 0;
virtual int64_t presentationTimeStampNs() const = 0;
virtual uint32_t textureWidth() const = 0;
virtual uint32_t textureHeight() const = 0;
virtual uint32_t visibleWidth() const = 0;
virtual uint32_t visibleHeight() const = 0;
```

| Property | Application meaning |
|---|---|
| `frameIndex()` | Reusable backing index. Use `changed` to detect a new selection rather than treating this index as a unique frame identifier. |
| `numResources()` | Number of textures or images making up the picture. The client library derives it from the frame dimensions. |
| `layout()` | How those resources represent colour and alpha. The client library derives it from the frame dimensions. |
| `presentationTimeStampNs()` | Selected frame's presentation timestamp in nanoseconds. |
| `textureWidth()`, `textureHeight()` | Backing dimensions, including padding. |
| `visibleWidth()`, `visibleHeight()` | Current visible content dimensions. |

`GraphicsTextureLayout::RGBA` uses one resource for a single-height frame: RGB for colour and A for alpha. `RGBA_SEPARATE_ALPHA` uses two resources for a double-height frame: resource 0 RGB for colour and resource 1 R for alpha. The client library derives each frame's layout and resource count from that frame's dimensions. The server does not supply a resource count.

GL frames expose:

```cpp
virtual GLenum textureTarget() const = 0;
virtual const std::vector<GLuint> &textureIds() const = 0;
```

Vulkan frames expose:

```cpp
struct VulkanImageResource
{
    VkImage image;
    VkImageView imageView;
};

virtual VkFormat imageFormat() const = 0;
virtual VkImageLayout imageLayout() const = 0;
virtual const std::vector<VulkanImageResource> &images() const = 0;
```

The returned textures and images provide correctly interpreted 8-bit RGB(A) output. Read dimensions from each frame: visible dimensions can change as streaming quality changes, while backing dimensions may remain larger.

### 5.7 Retain and release frames safely

Holding a shared frame reference keeps its picture available. Keep that reference until every graphics command reading the frame has completed.

Releasing the last reference allows the middleware to reuse the backing for another frame. Releasing a reference does not wait for queued graphics commands. Copying only a texture or image identifier does not keep its contents available.

The application must:

1. Retain a frame reference for each graphics submission using that frame, including unchanged acquisitions.
2. Observe completion of that graphics work using the application's graphics API.
3. Release the associated frame references after completion.
4. Release all frames and destroy the capture before destroying the graphics resources supplied at creation.

For GL, keep the appropriate context current when releasing resources that require GL cleanup. Retained frames keep their original picture and interpretation across supported resolution and colour changes.

Retaining every available frame does not stall decoding, audio or the playback clock. New capture frames are omitted until capacity becomes available; acquisition continues to return the current frame unchanged. Omitted frames are skipped rather than replayed later.

When using video textures, application graphics and display can add delay. Audio/video synchronization through that path is best effort. Applications can use the audio-delay control in §9 to help compensate for the delayed display.

### 5.8 Behavior during playback changes

| Playback point | Capture behavior |
|---|---|
| Before source setup or first selected frame | Acquisition returns a null frame. |
| `PAUSED` | Returns the prepared frame once selected, then the same frame unchanged. |
| `PLAYING` | Returns the current selected frame. |
| `SEEKING` / `SEEK_DONE` | Current selection is cleared; acquisition returns null until a new frame is selected. Previously retained frames remain valid. |
| Video-source flush | Clears the current selection until a new frame is selected. |
| `END_OF_STREAM` | Last selected frame remains current. |
| `STOPPED`, `FAILURE` or pipeline destruction | New delivery ends. Acquisition returns null; previously retained frames remain valid through their final use. Late releases are accepted. |

Attachment timing is defined in §5.3. Capture continues while its pipeline exists; when media stops, no new frames are produced.

A supported resolution or backing change preserves the total retention capacity established at setup, including older retained frames. A change that cannot be supported ends capture for that session while older retained frames remain valid and normal playback continues. Create a new pipeline for a source configuration outside the declared requirements.

## 6. Media metrics and playback identification

### 6.1 Select measurements

`IMediaPipeline` adds:

```cpp
virtual bool setMetricSubscription(const std::vector<MetricType> &types);
```

Every pipeline starts with an empty subscription. Select the complete set of types the application wants to receive. An empty vector disables metric delivery.

A successful call replaces the previous set atomically and returns only after the new set is effective. An unknown or duplicate type, `FAILURE`, communication failure or unsupported middleware returns `false` and leaves the previous set effective.

Selection is valid before or after `load()` and in every state except `FAILURE`. It persists across `load()`. All metric types are required; there is no partial subscription success or separate capability query.

```cpp
enum class MetricType : uint32_t
{
    VIDEO_FRAME_DROP = 1,
    // Value 2 is reserved and must not be reused.
    VIDEO_DECODE_ERROR = 3,
    AUDIO_DECODE_ERROR = 4,
    VIDEO_FRAME_REPEAT = 5,
    AUDIO_GAP = 6,
    BUFFER_UNDERFLOW = 7
};

enum class MetricPhase : uint32_t
{
    OCCURRENCE,
    STARTED,
    RESOLVED
};
```

| Type | Meaning | Notification form |
|---|---|---|
| `VIDEO_FRAME_DROP` | A frame eligible for presentation was discarded, including before decoding or after missing its display deadline. | One `OCCURRENCE` per affected frame. |
| `VIDEO_DECODE_ERROR` | Decoder failure or corruption affecting a video frame. | One `OCCURRENCE` per affected frame. |
| `AUDIO_DECODE_ERROR` | Decoder failure or corruption affecting an audio frame. | One `OCCURRENCE` per affected frame. |
| `VIDEO_FRAME_REPEAT` | Previous frame reused because the next frame was unavailable. | `STARTED`, then `RESOLVED`. |
| `AUDIO_GAP` | A gap in rendered audio, whatever the cause, including underrun, decode error or audio removed by the device. | `STARTED`, then `RESOLVED`. |
| `BUFFER_UNDERFLOW` | Decoder has insufficient input data. | `STARTED`, then `RESOLVED`. |

Frames removed by seek, source flush, end-of-stream cleanup or source reconfiguration are excluded from video drops. Regular frame repetition used to match display cadence is excluded from repeat observations. Silence present in the content and gaps that Middleware announces to the sink in advance are excluded from audio gaps. Gaps during seek, flush or rate-change position establishment are also excluded.

### 6.2 Receive observations

`IMediaPipelineClient` adds:

```cpp
virtual void notifyMetric(const MetricEvent &metric);
virtual void notifyEventsMissed(uint32_t count);
```

```cpp
struct MetricEvent
{
    MetricType type{MetricType::VIDEO_FRAME_DROP};
    MetricPhase phase{MetricPhase::OCCURRENCE};
    int32_t sourceId{-1};
    std::optional<int64_t> presentationTimeStampNs;
    std::optional<uint64_t> count;
    std::optional<uint64_t> durationNs;
    uint64_t observedAtMonotonicNs{0};
    int64_t observedAtUnixNs{0};
};
```

Every event identifies its type, phase and attached source. Both observation timestamps record when the middleware accepted the observation: monotonic time and Unix time, in nanoseconds.

`presentationTimeStampNs`, when present, identifies the affected stream position. For a single occurrence, it is the affected frame/sample timestamp when known, otherwise the best current stream timestamp. Multiple observations can therefore have the same timestamp.

For a repeated-frame or audio-gap interval, the stream timestamp identifies the repeated video frame or first missing audio frame. Optional values can be zero; presence is separate from value.

| Types | Phase | Required additional fields | Optional field |
|---|---|---|---|
| Drops and decode errors | `OCCURRENCE` | None | `presentationTimeStampNs` |
| Video repeat and audio gap | `STARTED` | None | `presentationTimeStampNs` |
| Video repeat and audio gap | `RESOLVED` | `count`, `durationNs` | `presentationTimeStampNs` |
| Buffer underflow | `STARTED` | None | `presentationTimeStampNs` |
| Buffer underflow | `RESOLVED` | `durationNs` | `presentationTimeStampNs` |

For a video-repeat interval, `count` is the number of repeated frames and `durationNs` is the interval duration. For a buffer-underflow interval, `durationNs` is the interval duration. For an audio gap, `count` is the number of missing audio frames and `durationNs` is the length of audio missing from the output. This duration equals the elapsed duration of substituted silence. If the device removes audio without silence, it equals the missing frame count multiplied by the frame duration. Other field combinations are discarded without affecting playback.

Notifications arrive on the normal pipeline-callback thread, in acceptance order for that pipeline. Override these callbacks to consume the selected metrics.

### 6.3 Aggregate observations and handle loss

- Count each `OCCURRENCE` as one. Those events carry no count field.
- Use a `RESOLVED` payload as the complete summary of an interval, even if its `STARTED` event was not received.
- A single repeated frame still produces a start and end pair.
- `notifyEventsMissed(count)` reports lost subscribed notifications and arrives before the following metric notifications.
- After loss, mark occurrence-derived totals for that interval as incomplete. Keep any active interval tracking; a later `RESOLVED` remains usable.
- Intentionally filtered types do not contribute to the missed count.

### 6.4 Change subscriptions during playback

| Change | Effect |
|---|---|
| Keep an interval type selected | Its active interval continues. |
| Remove an active interval type | That subscription's interval ends without a later `RESOLVED`. |
| Add an interval type while its condition is active | Starts measurement at enablement and measures only the selected interval. |
| Add an occurrence type | Delivery begins with the next observation. |

No historical observations are recreated. Pending notifications for removed types are discarded where possible; a callback already executing can finish.

Seek and source flush end affected intervals with a boundary `RESOLVED`. Frames removed by those operations are excluded from drops. Underflow is not started while seek is preparing the new decode position.

At `STOPPED`, observation ends after final interval resolutions. At `FAILURE`, observation ends and subscription changes fail. Setting a subscription in `STOPPED` is accepted but produces no observations there.

### 6.5 Read exact video counters

`IMediaPipeline` adds:

```cpp
virtual bool getFrameCounters(int32_t sourceId, VideoFrameCounters &stats) const;
```

```cpp
struct VideoFrameCounters
{
    uint32_t size{sizeof(VideoFrameCounters)};
    uint64_t renderedFrames{0};
    uint64_t droppedFrames{0};
    uint64_t corruptedFrames{0};
};
```

A successful call returns one exact, consistent snapshot for an attached video source. Subscription choices and lost notifications do not affect this query.

| Counter | Meaning |
|---|---|
| `renderedFrames` | Distinct frames eligible for presentation that were presented by the platform video output. |
| `droppedFrames` | Frames eligible for presentation that were discarded under the video-drop rules. |
| `corruptedFrames` | Distinct frames with decoder failure or corruption. Can overlap rendered or dropped frames. |

Total video frames equal `renderedFrames + droppedFrames`. Keep corrupted frames as a separate classification rather than adding them to that total.

Counters increase over the source lifetime. Seek, source flush, pause/play, rate changes, underflow and end of stream preserve them. Repeated display refreshes, frames used only internally by the codec and prepared frames never displayed are excluded. `renderFrame()` counts a displayed paused frame once.

The query returns `false`:

- Before successful `allSourcesAttached()`.
- For an unattached source or a non-video source.
- In `FAILURE`, or after stop has destroyed the video output.
- When a capture is attached.
- When all three counters are unavailable, including older middleware.

The existing `getStats(sourceId, renderedFrames, droppedFrames)` remains supported.

### 6.6 Capture restrictions and retained callbacks

Capture pipelines report observations available before video reaches the application: decode errors, audio gaps and underflow. Drops or repeats introduced by application composition are measured by the application.

`getFrameCounters()` returns `false` for capture pipelines because final video presentation takes place in the application.

`setReportDecodeErrors()` is deprecated but retains existing behavior. Selecting decode-error metrics is the new application path. The legacy toggle alone does not enable `notifyMetric()`.

`notifyBufferUnderflow()` remains supported. Selecting `BUFFER_UNDERFLOW` can therefore deliver both forms of notification. `notifyQos()`, `notifyFirstFrameReceived()` and `notifyPlaybackError()` remain independent of the subscription.

### 6.7 Associate measurements with a playback

`IMediaPipeline` adds:

```cpp
virtual bool setPlaybackSessionId(const std::string &playbackSessionId);
```

The application supplies a UUID identifying one logical playback, using the same value with other middleware involved in that playback. A fresh playback, including replay of the same asset, normally uses a new UUID.

The identifier applies to the whole pipeline. It is separate from source identifiers, key-session identifiers, the asset URL and the persistent-license identifier.

Use standard hyphenated UUID text: `8-4-4-4-12` hexadecimal digits. The text is preserved as supplied, with no restriction to a particular UUID generation version. Empty or malformed input is rejected.

Assign initially before `allSourcesAttached()`, including before `load()`. `true` means the identifier is installed. `false` preserves the previous value and covers invalid input or timing, `FAILURE`, communication failure and unsupported middleware.

With no assigned identifier, playback and local metrics remain functional and unassociated. The middleware generates no replacement UUID.

To reuse the same attached sources for a compatible new asset:

1. Pause and wait for `PAUSED`.
2. Either flush every source carrying old-asset media and wait for every `notifySourceFlushed()`, or call `setPosition()` and wait for `SEEK_DONE`.
3. Set the new playback identifier and check success.
4. Configure timestamps and position as needed, supply new media and resume.

Hold renewed data-request responses until assignment succeeds. `SEEK_DONE` confirms the flushing seek call; preparation of new media follows, so waiting for a subsequent `PAUSED` can itself require new media.

Replacement is allowed only after that complete reset and before new media is supplied or presentation resumes. A partial source flush, track switch alone, pending or failed reset, active playback or `STOPPED` is an invalid replacement boundary.

This reuse retains the compatible source set and uses no second `allSourcesAttached()`, `stop()` or `load()`. Ordinary seeks and flushes within the same playback retain the identifier.

Assignment changes no playback state, counters or subscriptions. Queued and late observations from the previous playback keep their original association. The API adds no identifier field to `MetricEvent`.

## 7. Persistent licenses and key status

### 7.1 Acquire and save a persistent license

1. Create `IMediaKeys` for the required key system.
2. Create a session with `KeySessionType::PERSISTENT_LICENCE`.
3. Call `generateRequest()` with the content's initialization data.
4. Send the `onLicenseRequest()` message to the license service and pass its response to `updateSession()`.
5. After a successful update, call `getCdmKeySessionId()` and save the returned identifier.
6. Call `closeKeySession()` when the live session is no longer needed. Stored license data remains available.

The saved identifier is opaque: store and return it unchanged. The integer `keySessionId` identifies a live handle; saving that integer does not allow restoration after a restart.

### 7.2 Restore using the saved identifier

`IMediaKeys` retains the Firebolt Media 8 operation. It adds no new function:

```cpp
virtual MediaKeyErrorStatus loadSession(int32_t keySessionId, const std::string &cdmKeySessionId) = 0;
```

The `cdmKeySessionId` argument is the saved persistent identifier that `getCdmKeySessionId()` returned (§7.1).

To restore:

1. Create `IMediaKeys` for the same key system.
2. Create a fresh `PERSISTENT_LICENCE` session and obtain its new `keySessionId`.
3. Call `loadSession()` with that handle and the saved persistent identifier.
4. On `OK`, use the restored session without a new license acquisition.

| `MediaKeyErrorStatus` | Application meaning |
|---|---|
| `OK` | Stored data was found and restored. |
| `SESSION_NOT_FOUND` | No stored session exists for the supplied identifier. Added result value. |
| `NOT_SUPPORTED` | Restore is unsupported by the middleware, platform or key system. |
| `INVALID_STATE` | The handle is not a fresh loadable persistent session, or that persistent identity is already open. |
| `BAD_SESSION_ID` | The target live handle does not exist. |
| `FAIL` | Restore failed because of storage, communication, key-system or internal failure. |

A load attempt initializes the handle even when no stored data is found. After `SESSION_NOT_FOUND`, create a new handle before requesting a new license or trying another saved identifier.

The persistent identifier is the `cdmKeySessionId` argument of `loadSession()`. Content initialization data continues to belong to `generateRequest()`.

### 7.3 Remove a persistent license completely

`IMediaKeysClient` adds:

```cpp
virtual void onLicenseRelease(int32_t keySessionId,
                              const std::vector<unsigned char> &message,
                              const std::string &url);
```

Applications using persistent-license removal must handle this callback.

1. Call `removeKeySession()` on an open persistent session.
2. Handle the `KeyStatus::RELEASED` update and the release message delivered through `onLicenseRelease()`.
3. Send the release message to the indicated license-service URL for the key system.
4. Pass the service's acknowledgement to `updateSession()`.
5. After that update succeeds, delete the application's saved persistent identifier.

Successful removal acceptance alone does not prove stored data has been deleted. The acknowledgement update completes removal. A later restore then returns `SESSION_NOT_FOUND`.

`closeKeySession()` closes the live session and preserves stored data. Use the removal workflow when the stored license must be deleted.

### 7.4 Added key-status values

`onKeyStatusesChanged()` can report two additional `KeyStatus` values, appended after the existing values:

| Added status | Meaning |
|---|---|
| `OUTPUT_DOWNSCALED` | Output has been reduced in resolution under the content-protection policy. |
| `USABLE_IN_FUTURE` | The key is not yet usable; the key system can report future usability. |

A downscaled-output condition is now reported as `OUTPUT_DOWNSCALED` instead of being folded into `INTERNAL_ERROR`. Adding `USABLE_IN_FUTURE` provides the status representation; actual reporting depends on key-system support.

## 8. Batch decryption

`IMediaPipeline` adds:

```cpp
virtual bool setBatchDecryption(bool batchDecryption) = 0;
```

Batch decryption groups encrypted media buffers for decryption. It can reduce CPU work at the cost of added latency before decryption begins.

- Default: `false` on pipeline creation.
- Call after successful `load()` and before `allSourcesAttached()`.
- `true` enables batch mode; `false` selects individual-buffer decryption.
- The call returns `true` after the setting is effective.
- Invalid call timing, communication failure or unsupported middleware returns `false`.

The batch corresponds to the group of media segments supplied by the client. This control is suited to playback that can tolerate the added latency, such as video on demand. Keep batch mode disabled for low-latency playback that needs immediate decryption.

## 9. Audio presentation delay

`IMediaPipeline` adds:

```cpp
virtual bool setAudioDelay(int64_t delayNs) = 0;
virtual bool getAudioDelay(int64_t &delayNs) const = 0;
```

Applications can use audio presentation delay to help compensate for delayed display when using video textures. This pipeline-level control changes when audio is presented relative to its original presentation timestamp.

| `delayNs` | Effect |
|---|---|
| Positive | Present audio later. |
| Negative | Present audio earlier. |
| Zero | Remove the timing adjustment. |

Use nanoseconds. For example, `50'000'000` requests audio 50 milliseconds later. The adjustment preserves the decoded audio timestamps.

`setAudioDelay()` is valid in `PAUSED` or `PLAYING`. It returns `true` after the setting is effective. Other states, communication failure or unsupported middleware return `false`.

`getAudioDelay()` writes the current delay into its output parameter on success. It returns `false` when audio-delay reporting is unsupported.

When using video textures, measure any extra delay introduced by the application's graphics and display path. Use this control to adjust audio timing to match that path.

## 10. Application migration checklist

| Application need | Action |
|---|---|
| Continue existing playback | Retain existing playback, source, data-delivery and callback usage, with these changes. The server prepares the pipeline after `allSourcesAttached()`, and media requests start after the initial `PAUSED` (§4.1). After `allSourcesAttached()` returns `true`, handle `FAILURE` as well as `PAUSED`. `renderFrame()` returns `false` until the first video frame is received. A client that calls `renderFrame()` as soon as it receives the initial `PAUSED` waits for `notifyFirstFrameReceived()` for the video source and calls it again. |
| Add video texturing for applications that need it | Create a typed capture, attach before source setup, and check setup success. Retain frames through graphics completion. |
| Measure playback quality | Implement metric and missed-event callbacks, then select the required metric types. |
| Report total video frames | Use `getFrameCounters()` where supported; total is rendered plus dropped. Keep corruption separate. |
| Run against older middleware | Check operation results and creation pointers. Keep `getStats()` as the existing two-counter path when the three-counter query is unavailable. |
| Associate a new playback | Assign its UUID before source setup, or at the complete paused reset boundary in §6.7. |
| Save a license for later use | Save the persistent identifier after successful acquisition. Restore it into a fresh live handle. |
| Delete a persistent license | Handle the release callback and complete the service acknowledgement before deleting the saved identifier. |
| Reduce decryption CPU work | Enable batch mode before source setup when its latency is acceptable. |
| Compensate for delayed display when using video textures | Set audio delay in `PAUSED` or `PLAYING` and check success. |

New capture, metric and timing operations can be unavailable on older middleware. Saved-identifier restore reports `NOT_SUPPORTED` when unavailable. Applications must handle these results rather than assuming feature support from successful pipeline creation.

## Appendix A. Revision history

| Document version | Date | Summary |
|---|---|---|
| 0.1 | 2026-11-25 | First draft of this document, covering the Firebolt Media 8 API and Firebolt Media 9 additions and changes. |
| 0.2 | 2026-12-10 | Corrects the persistent-license restore description to use the existing `loadSession(keySessionId, cdmKeySessionId)` operation. |
| 0.3 | 2026-12-11 | Removes `AUDIO_FRAME_DROP`, reserves value 2 and defines rendered-audio gap metrics. |
| 0.4 | 2026-12-15 | Corrects the texture-resource description and removes `maxResourcesPerFrame`, `supportsProtectedContent` and `supportsHdr` from `VideoFrameCaptureCaps`. The format is carried per frame by `layout()` and `numResources()`. |
| 0.5 | 2026-12-18 | Defines asynchronous capture setup: early checks return `false` from `allSourcesAttached()`, the capture pool is created at `PAUSED`, and a failure after the early checks is terminal. Removes `detachVideoFrameCapture()`. A capture binds to one pipeline and cannot be reused. Adds the `play()` and `renderFrame()` rules for capture pipelines. |
| 0.6 | 2026-12-18 | Separates the Firebolt Media 8 and Firebolt Media 9 setup flows in §4.1 and labels the `IDLE` and `PAUSED` descriptions for each version in §4.3. Aligns the capture setup steps in §5.3. Documents the retry after an early rejection and the fallback to video-plane output with a new pipeline. |

### What changed in version 0.6

- Stated in §5.3 that an early rejection from `allSourcesAttached()` does not use up the one successful call, and that the application can retry on the same pipeline and capture. Described `PAUSED` as the normal path after an accepted call.
- Stated in §5.3 that switching to video-plane output needs a new pipeline without a capture, because there is no detach operation.
- Specified in §4.1 how an early `pause()` and `play()` after `allSourcesAttached()` behave, including back to back: accepted in the order received, no wait and no retry, the last command sets the target state, `PAUSED` is reported before `PLAYING`, and media requests start after `PAUSED`. A capture pipeline returns `false` from `play()` until the pool is configured.
- Made the initial `PAUSED` conditional in §4.1, §4.3 and §5.3: after `allSourcesAttached()` returns `true`, the application receives `PAUSED` or `FAILURE`. Applications handle both callbacks, and destroy the pipeline after `FAILURE`.
- Defined `renderFrame()` before media arrives (§4.1, §5.3): it returns `false` until the pipeline has received its first video frame. The application waits for `notifyFirstFrameReceived()` for the video source and calls it again. The server does not queue the request. This applies to every pipeline, because the initial `PAUSED` now comes before any media.
- Stated in §5.3 that the pool exists and the client library holds its metadata before the application receives `PAUSED`, and that a failure replaces `PAUSED` with `FAILURE`. `getCapabilities()` is gated on the initial `PAUSED` callback and returns `SESSION_NOT_READY` before it. `play()` is gated on pool configuration and returns `false` until the server has configured the pool, so a call that arrives after the pool exists but before the callback succeeds. `renderFrame()` needs the configured pool and the first video frame, so it can return `false` after the pool is configured.
- Clarified in §4.1 that `pause()` resets the target to `PAUSED` even when the pipeline is in `PAUSED` with the target `PLAYING`, and that a `play()` retry applies only when the call returned `false` because the pool is not configured. Updated the "Continue existing playback" row in §10 for the `renderFrame()` and `FAILURE` changes.
- Split §4.1 into the steps that are common to both versions, the Firebolt Media 8 flow (the application starts preparation with `pause()` or `play()`) and the Firebolt Media 9 flow (the server prepares the pipeline and the application waits for `IDLE` and `PAUSED`).
- Labelled the `IDLE` and `PAUSED` rows of §4.3 with the Firebolt Media 8 and Firebolt Media 9 meaning.
- Renamed section 4 to "Playback and media delivery". Added the pipeline-setup delta to section 2.
- Changed step 6 of the capture setup in §5.3: wait for `PAUSED`, query the capabilities, and then call `play()`.

### What changed in version 0.5

- Defined the asynchronous capture setup, the one-pipeline rule and the `play()` and `renderFrame()` rules for capture pipelines in §5.3.
- Removed `detachVideoFrameCapture()` from the definition.

### What changed in version 0.4

- Stated that the client library derives `numResources()` and `layout()` for each frame from that frame's dimensions. A single-height frame has one resource and layout `RGBA`. A double-height frame has two resources and layout `RGBA_SEPARATE_ALPHA`.
- Removed `maxResourcesPerFrame`, `supportsProtectedContent` and `supportsHdr` from `VideoFrameCaptureCaps`. Protected content and HDR capture are not needed. The format is carried per frame by `layout()` and `numResources()`.
- Stated that the server does not supply a resource count.

### What changed in version 0.3

- Removed `AUDIO_FRAME_DROP` and reserved value 2 without changing the other metric values.
- Defined `AUDIO_GAP` for any gap in rendered audio, its exclusions, and its missing-frame count and duration.
- Updated capture-pipeline and Netflix mappings for audio gaps.

### What changed in version 0.2

- Removed the `loadSession()` overload from §7.2 and the summary. The `v1.0.0` header already declares `loadSession(int32_t, const std::string &)`, so the overload cannot coexist.
- Described restore with the existing operation, and kept the added `SESSION_NOT_FOUND` result.
- Corrected the `loadSession()` row of the retained-operations table.

### What changed in version 0.1

- Summarized the retained client API by application task.
- Defined capture, media metrics, playback identifiers, persistent-license changes, key statuses, batch decryption and audio presentation delay.
- Defined application ordering, completion handling, frame lifetime and migration steps.
