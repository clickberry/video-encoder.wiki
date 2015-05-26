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