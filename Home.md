Welcome to the Clickberry Encoder wiki!

Clickberry Encoder was developed for helping companies to make a process of video content delivering for various devices easier. The service encodes videos for `mp4` and `webm` formats to reach all major web browsers and mobile devices. 

Clickberry Encoder supports various source formats, codecs and resolutions including Full HD and Ultra HD.

* [Installation](#installation)
* [Web UI](#web-ui)
* [API](#api)
* [Architecture Overview](#architecture-overview)
* [Supported Formats](#supported-formats)
* [Limitations](#limitations)
* [Terms of Use](#terms-of-use)
* [Privacy Policy](#privacy-policy)
* [Contacts](#contacts)

# Installation
1. Install Clickberry Encoder from Azure Marketplace.

2. Go to Azure Management Portal, select installed VM and go to *Endpoints* tab.

3. Open up the HTTP 80 port for VM so you can connect to Clickberry Encoder using your Browser.

    ![](blob/master/wiki/images/http80.png?raw=true)

4. Open a Browser and go to DNS name specified by corresponding Cloud Service containing VM.

    ![](blob/master/wiki/images/browse.png?raw=true)

5. First time you open Clickberry Encoder in browser you will be redirected to Settings page to specify required parameters:
    * *ServiceBus Connection String* (service bus connection for internal communication)
    * *Storage Connection String* (BLOB storage service connection for storing videos)
    
    ![](blob/master/wiki/images/settings.png?raw=true)

    You can find connection strings in corresponding services in your Azure Management Portal. Set your connection strings and click *Save*.

6. You will be redirected to home page with video upload form and code samples.

7. You can start using Clickberry Encoder through [Web UI](#web-ui) or [API](#api).

8. If you have any questions [contact us](#contacts).

# Web UI
Each encoder VM has web-based user interface.

**Note.** To open the Web UI in browser you have to add HTTP endpoint on 80 port for VM.

Name | Address | Description 
:--- | :--- | :--- 
[Home Page](#home-page) | / | Home page with upload form (for manual video uploading) & code samples
[Settings Page](#settings-page) | /settings | Encoder Settings

## Home Page
Page for manual video uploading.

![](blob/master/wiki/images/encoder-webui_preview.png?raw=true)

Moreover, below the upload form there are code snippets in popular programming languages (Python, Node.js, C#, etc.) for interacting with [Encoder API](#api) programmatically. 

You can copy and paste code snippet to your application to bootstrap integration with Clickberry Encoder.

## Settings Page

![](blob/master/wiki/images/settings.png?raw=true)

Here you can view and update encoder settings:
* *ServiceBus Connection String* (service bus connection for internal communication)
* *Storage Connection String* (BLOB storage service connection for storing videos)

# API
Each VM have a REST API to accept videos for encoding. No matter which particular VM will be chosen to upload video, since each VM is connected to the same Service Bus service and all VMs exchange data within it.

API | Address | Description 
:--- | :--- | :--- 
[Videos](Videos API) | /api/videos | Accepts videos for encoding.

# Architecture Overview
![](blob/master/wiki/images/Shiva-Encoder.png?raw=true)

Microsoft Azure Clients can install one or many Clickberry Encoder instances from Marketplace into their Azure accounts. The number of installed instances depends of the client needs. More instances means higher productivity of the whole system. 

The system is designed to be robust and scalable, since it has no SPOF (single point of failure). Multiple VMs provide robust and scalable API which can be load-balanced within HTTP endpoint on Azure Cloud Service and multiple encoding services. If one of VM instances fails other instances will do it's job. Other parts: ServiceBus and Blob/CDN services are fault-tolerant and scalable by design, as distributed systems.

1. After installation client can upload videos to any running instance through [HTTP API](#api).
2. Once video has been uploaded tasks for encoding in different formats and different resolutions will be created and pushed to Service Bus cloud service. Unique HTTP addresses for each future video files will be generated.
3. The client receives links to files on CDN where encoded videos will be placed.
4. Encoder service from the same Virtual Machine and Encoders from different VMs will concurrently compete for tasks from Service Bus.
5. After Encoder receives a task from Service Bus, It downloads video for encoding, encodes video with required parameters and uploads to specified path on CDN already known by the client.
6. Since Encoder is a standalone application placed in the VM image, It can be installed on desktop PCs or client's servers to maximize productivity of the system.
7. Local Encoders should be properly configured to connect to cloud Service Bus and CDN services.

For more information about Clickberry Encoder on PCs please contact us via support@clickberry.com

# Supported Formats

Input formats
* MOV
* MPEG4
* MP4
* AVI
* WMV
* MPEGPS
* FLV
* 3GPP
* WebM

Output formats
* MP4/AAC
* WebM/Vorbis

Output resolutions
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

# Limitations

v1.0 limitations:
* 2GB maximum video file size for uploading (IIS limitation)
* Recommended Microsoft Azure VM size is A1 (1 core and 1,7 GB of memory) or bigger.
* Single video stream.

# Terms of Use

Read about Terms of Use [here](Terms-of-Use).

# Privacy Policy

Read about our Privacy Policy [here](Privacy-Policy).


# Contacts
For all questions you can reach us via support@clickberry.com