Welcome to the Clickberry Video Encoder wiki!

Clickberry Video Encoder was developed for helping companies to make a process of video content delivering for various devices easier. The service encodes videos for `mp4` and `webm` video formats up to `1080p` resolution to reach all major web browsers and mobile devices.

* [Architecture Overview](#architecture-overview)
* [API](#api)
* [Messaging Format](#messaging-format)
* [Supported Formats and Limitations](#supported-formats-and-limitations)


# Architecture Overview
![](blob/master/wiki/images/Shiva-Encoder.png?raw=true)

Microsoft Azure Clients can install one or many Clickberry Encoder instances from Marketplace into their Azure accounts. The number of installed instances depends of the client needs. More instances means higher productivity of the whole system.

1. After installation client can upload videos to any running instance through [HTTP API](#api).
2. Once video has been uploaded tasks for encoding in different formats and different resolutions will be created and pushed to Service Bus cloud service. Unique HTTP addresses for each future video files will be generated.
3. The client receives links to files on CDN where encoded videos will be placed.
4. Encoder service from the same Virtual Machine and Encoders from different VMs will concurrently compete for tasks from Service Bus.
5. After Encoder receives a task from Service Bus, It downloads video for encoding, encodes video with required parameters and uploads to specified path on CDN already known by the client.
6. Since Encoder is a standalone application placed in the VM image, It can be installed on desktop PCs or client's servers to maximize productivity of the system.
7. Local Encoders should be properly configured to connect to cloud Service Bus and CDN services.

# API
Each VM have a REST API to accept videos for encoding. No matter which particular VM will be chosen to upload video, since each VM is connected to the same Service Bus service and all VMs exchange data within it.

API | Address | Description 
:--- | :--- | :--- 
Home Page | / | Home page with upload form (for manual video uploading) & code samples
[Videos](Videos API) | /api/videos | Accepts videos for encoding.

# Messaging Format
Encoder uses Service Bus to exchange messages between different parts of the system. When new video uploaded within API new messages created in the Service Bus. One message for each encoding task. Encoders concurrently retrieve messages for encoding with all required metadata. When encoder completes encoding it marks message as completed so it can be removed from the Service Bus queue.

## Video Encoding Message
Name | Description | Example
:--- | :--- | :--- 
Type | Encoding type. | 1 (for video encoding).
SourceUri | Source video file URI. | 
Uri | File URI to place encoded video to. | 
ContentType | File content type. | video/mp4
IsVideoCopy | Defines whether video copy required. | 1
IsAudioCopy | Defines whether audio copy required. | 1
VideoWidth | Width of the video in pixels. | 1920
VideoHeight | Height of the video in pixels. | 1080
MediaContainer | Name of the media container. | mp4
VideoCodec | Name of the video container. | avc
VideoBitrate | Video bitrate, kbps. | 3000
FrameRate | Video frame rate. | 29.97
KeyFrameRate| Video key frame rate. | 10
VideoProfile | Video profile. | baseline
VideoRotation | Video rotation. | 0.0
AudioCodec | Audio codec. | mp3
AudioBitrate | Audio bitrate, kbps. | 192

## Screenshot Encoding Message
Name | Description | Example
:--- | :--- | :--- 
Type | Encoding type. | 2 (for screenshot encoding).
SourceUri | Source video file URI. | 
Uri | File URI to place encoded screenshot to. | 
ContentType | File content type. | image/jpeg
ImageFormat | Image format. | jpeg
TimeOffset | Time offset in seconds. | 22.456
ImageWidth | Image width. | 1920
ImageHeight | Image height. | 1080
VideoRotation | Video rotation. | 0.0

# Supported Formats and Limitations

## Description
This is documentation section for multimedia formats supported by Encoder.

## Output
In dependence on input video resolution, will calculated different output resolutions.
Coefficient values:

| Height | k     |
|--------|-------|
| 1080   | 3     |
| 720    | 2     |
| 480    | 1.334 |
| 360    | 1     |

Parameters description:

| Parameter | Description                                           |
|-----------|-------------------------------------------------------|
| Width     | Width of the video frame input video file             |
| Height    | Height of the video frame input video file            |
| newWidth  | Width which will be added to output resolutions list  |
| newHeight | Height which will be added to output resolutions list |

AspectRatio = Width / Height.
If Height > 1080 then newHeight = Height and newWidth  = Width
For each value of k in dependence on Height:
newHeight = Height / k;
newWidth = newHeight * aspectRatio.

## Media Info
Input video metadata adjusted for encoding and these parameters passed to the encoding.

### Video
#### Video Stream
If the video strem count not equal 1 then video file is not supported.

#### Multiplicity
If the width or height is not the multiplicity of value, then it cut.

| Constraint | Value |
|------------|-------|
| Mul        | 2     |

#### Width
If value out of bounds then video file is not supported.

| Constraint | Value |
|------------|-------|
| MaxWidth   | 32766 |
| MinWidth   | [Mul](#Multiplicity)   |

#### Height
If value out of bounds then video file is not supported.

|  Constraint |  Value |
|-------------|--------|
| MaxHeight   | 32766  |
| MinHeight   | [Mul](#Multiplicity) |

#### Video Bitrate
If video bitrate less or equal **MinVideoBitrate** then video file is not supported.

|  Constraint     |  Value |
|-----------------|--------|
| MinVideoBitrate | 0      |

For different video frame size and values of bitrate, the input value of bitrate adjust with specific values.

_______**Constraint**________________________________**Value**___________________

| Size         | Bitrate(kBit/sec) | Input value more Bitrate(kBit/sec) | Input value less or equal Bitrate |
|--------------|-------------------|------------------------------------|-----------------------------------|
| >= 1920*1080 | 8000              | 8000                               | Input value                       |
| >= 1280*720  | 5000              | 5000                               | Input value                       |
| >= 854*480   | 2500              | 2500                               | Input value                       |
| < 854*480    | 1000              | 1000                               | Input value                       |

#### Frame Rate
If framerate mode is Variable and frame rate is 0 then framerate set FrameRate. If value out of bounds then framerate set MaxFrameRate or MinFrameRate respectively.

|  Constraint  |  Value |
|--------------|--------|
| FrameRate    | 25     |
| MaxFrameRate | 60     |
| MinFrameRate | 10     |

#### Key Frame Rate
If value out of bounds then key framerate set DefaultKeyFrameRate.

|  Constraint         |  Value |
|---------------------|--------|
| DefaultKeyFrameRate | 10     |
| MaxKeyFrameRate     | 60     |
| MinKeyFrameRate     | 1      |

#### Media Container
If value is not exist  then video file is not supported.

#### Video Codec
If value is not exist  then video file is not supported. Depending on the format in which video will be encoded is set video codec.

|  Media Container |  Video Codec |
|------------------|--------------|
| Mp4              | Avc          |
| Webm             | Vp8          |

#### Video Profile
Only for Mp4 format. Depending on video profile of the original video set Baseline or Main profiles.

|  Input Profile |  Output Profile |
|----------------|-----------------|
| Baseline       | Baseline        |
| any other      | Main            |

#### Rotation
Depending on the value swaps the width(w) and height(h).

| Degree |  Width | Height |
|--------|--------|--------|
| 0      | w      | h      |
| 90     | h      | w      |
| 180    | w      | h      |
| 270    | h      | w      |

### Audio 
#### Audio Stream
If the audio strem count more 1 then video file is not supported.

#### Audio Channels
If audio channels is not equal 1, 2 or 6 then video file is not supported.

#### Audio Bitrate
If audio bitrate less or equal MinVideoBitrate then video file is not supported.

|  Constraint     |  Value |
|-----------------|--------|
| MinAudioBitrate | 0      |

If audio bitrate less (audio samplerate)*(audio channels) then video file is not supported.
If audio bitrate less or equal DefaultAudioBitrateOneChannel then audio bitrate set is DefaultAudioBitrateOneChannel.

|  Constraint                   |  Value |
|-------------------------------|--------|
| DefaultAudioBitrateOneChannel | 64000  |

For different video frame size and values of bitrate, the input value of the adudio bitrate adjust with specific values.

#### Video frame size more or equal 1280*720
**Video frame size more or equal 1280*720**
________**Constraint**________________________________**Value**__________________

| Audio channel | Audio Bitrate(kBit/sec) | Input value more Bitrate(kBit/sec) | Input value less or equal Bitrate |
|---------------|-------------------------|------------------------------------|-----------------------------------|
| 1             | 128                     | 128                                | Input value                       |
| 2             | 384                     | 384                                | Input value                       |
| 6             | 512                     | 512                                | Input value                       |

**Video frame size less 1280*720**
________**Constraint**_______________________________**Value**__________________

| Audio channel | Audio Bitrate(kBit/sec) | Input value more Bitrate(kBit/sec) | Input value less or equal Bitrate |
|---------------|-------------------------|------------------------------------|-----------------------------------|
| 1             | 64                      | 64                                 | Input value                       |
| 2             | 128                     | 128                                | Input value                       |
| 6             | 196                     | 196                                | Input value                       |

#### Audio Codec
If exist audio stream and value is not exist  then video file is not supported. Depending on the format in which video will be encoded is set audio codec.

|  Media Container |  Video Codec |
|------------------|--------------|
| Mp4              | Aac          |
| Webm             | Vorbis       |

### Screenshot
#### Width
If value out of bounds then video file is not supported.

| Constraint | Value |
|------------|-------|
| MaxWidth   | 32766 |
| MinWidth   | 2     |

#### Height
If value out of bounds then video file is not supported.

|  Constraint |  Value |
|-------------|--------|
| MaxHeight   | 32766  |
| MinHeight   | 2      |

#### Time Offset
Set time offset related of video duration for generate screenshot.

|  Constraint       |  Value |
|-------------------|--------|
| RelatedTimeOffset | 0.3    |