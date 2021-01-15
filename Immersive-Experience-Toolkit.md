## Overview
The purpose of this section is to explain what the Immersive Experience Toolkit is, and how it is intended to be used within VMS software. 

## Background
Pelco’s Optera, multi-sensor cameras each produce multiple video streams -- 3 to 6 depending on the model.  These streams are of two types: full-resolution component streams (2 to 5 of them), showing unique, non-overlapping portions of the camera’s total field of view; and a lower-resolution “mosaic” stream, which combines all of the component streams into a single large, but lower than full resolution image.

Although all streams from these cameras can be viewed independently with standard video client software, the individual streams provide a warped, incomplete view of the scene.  The intended viewing experience for these cameras requires special de-warping software that can combine the multiple component streams into a single, “immersive experience” presentation.  This software has been packaged into the Immersive Experience Toolkit so that it can be incorporated into a wide variety of VMS client solutions with a minimum of engineering effort.

## The Immersive Experience Toolkit
The Immersive Experience Toolkit (or ImExTk, “I-Mex-T-K”) contains the special de-warping software that is needed to provide the full “Panomersive” viewing experience for Pelco’s Optera cameras.  The purpose of the ImExTk is to make it as easy as possible to add full support of these new cameras to any VMS software, whether Pelco’s own or 3rd-party solutions.

At the core of the toolkit is the ImExTk DLL, which is intended to be directly usable, as-is, by VMS software.  For a detailed programmer’s guide to this DLL, see “ImExTk DLL Interface Guide.html,” but as a high-level overview, is major features are:
* Combines multiple streams into a single, de-warped view with controllable pan, tilt and zoom.
* Provides multiple view types: immersive (virtual PTZ) or situational awareness (Mercator or “fisheye” projections, showing all video data at once).
* Supports multiple, simultaneous views of one or more cameras, each with independent virtual PTZ control.
* Includes functions for mapping points between view and world coordinates, so that positions can be correlated between multiple views of the same camera.
* Can be configured to automatically limit virtual PTZ controls to the camera’s field of view.
* Utilizes OpenGL for hardware-accelerated rendering directly into video hardware or into client-supplied RAM buffers.
* Has a simple ‘C’ language programming interface, enabling it to be used by applications written in a variety of languages including C++, C#, or Java.

### Relationship to VMS Software
Figure 1 below shows how the ImExTk software is intended to fit into a larger VMS product.   Specifically, it shows how video data is streamed from a video frame source (e.g., a camera, or a previously stored recording) into the ImExTk DLL, and rendered into a Window in the VMS’s client GUI using OpenGL to draw directly into video memory.  It also shows how the GUI can simultaneously send “View Control” commands to the ImExTk DLL in order to achieve virtual PTZ of the resulting view.

Note that while this diagram depicts a single view, the ImExTk DLL actually supports multiple frame sources and multiple views of each frame source (up to resource and performance limits of the host computer) so that one can create multiple, independently controllable views of one or more Optera cameras.
 
Figure 1: Immersive Experience Architecture
The key take-away from Figure 1 is that the ImExTk software is primarily responsible for view generation, while the VMS software is responsible for accessing, decoding and time-synchronizing all video streams and then providing that video data (along with certain metadata, described later) to the ImExTk software.  Further, since the View Generator relies on OpenGL, the VMS is responsible for some amount of OpenGL setup and coordination as described later in this document.

## Toolkit Design Considerations
### Portability
The ImExTk needs to be useful to any and all VMS providers that support Pelco’s multi-sensor cameras.  This obviously includes Pelco’s own VMS software, but it also includes 3rd-party solutions that run on a variety of platforms and are implemented in a variety of programming languages.

In particular, the software that makes up the ImExTk DLL needs to be as portable as possible.  In practice this means that it should be easily compiled for on a variety of platforms (e.g., Windows, Linux , Mac,).  To achieve that goal, the following design criteria apply to the ViewGen library:
* Internally developed in C/C++ , with ‘public’ interface written in C, to allow easy binding to most other languages (e.g., C#, Java)
* Minimum dependency on 3rd-party code.  The ViewGen library depends on the following 3rd-party components, which are each available on a wide variety of platforms.
  * C++11 standard libraries
  * OpenGL: libopengl and the OpenGL Extension Wrangler (glew) library

#### Relationship to Pelco SDK
In order to meet its portability/reusability goals, the ImExTk is entirely independent of the Pelco SDK.  However, it is expected that the functionality of the ImExTk will ultimately be provided as part of the Pelco SDK.  That would most likely involve the creation of a thin SDK “wrapper” around the ViewGen library, so that its public interface would be consistent with other SDK components and would make use of SDK-specific data types as appropriate.  Inside this wrapper, however, it would ideally use the ImExTk code as-is, in order to make it easy to incorporate future updates of the ImExTk into the SDK.

### OpenGL Hardware Acceleration
In order for the ViewGen library to efficiently generate multiple de-warped views from multiple high-resolution video streams, it needs to be able to use graphics acceleration hardware on the client GUI.  To that end, OpenGL was chosen as the most ubiquitous, cross-platform interface available for that purpose.

However, while OpenGL itself is very portable, the specifics of creating an OpenGL context for a particular hardware/software environment are very much platform-specific, so this design choice does force some OpenGL requirements onto the VMS code.

### View Layout Metadata
Multi-sensor camera models vary in their number of component video streams as well as in how each stream is intended to be viewed relative to other streams from the same camera.  For example, one stream might be intended to be rendered in a specific portion of the left side of the immersive view, while another stream is the rendered on the right.  Moreover, cameras can produce “mosaic” streams, from which the ImExTk must extract multiple sub-frames, each rendered to a different portion of the immersive view.

The VMS software must access this metadata and use it to configure the target View Generator object.  The camera makes this data available in a number of ways, but it is up to the VMS to store this data along with archived recordings so that it is always available for immersive playback of recorded content. One of the ways the camera provides this data is by embedding it into H264 user-data packets, so it is expected that most VMS recorders will be able to automatically store this extra layout information without any changes to their software.

Note that the VMS should not need to be aware of the format of this data.  The ImExTk provides functions to facilitate the extraction of this layout metadata from an H264 stream into simple character strings that the VMS.  The VMS can then supply these metadata strings along with decoded video frames to the ImExTk without ever needing to know anything about the string’s contents.

## VMS Requirements
The VMS requirements have been described indirectly already, but to summarize, the VMS must support the following:
* OpenGL: VMS code is expected to be able to create all necessary OpenGL contexts using whatever platform/language-specific are required – e.g., wgl for windows.
  * Certain ImExTk DLL functions must be called with a currently selected OpenGL context. 
  * Thread-safety between multiple OpenGL contexts is the responsibility of the VMS.
* H264 video transmission and decoding:  While the ImExTk provides some functionality for parsing H264 user-data packets, it otherwise does not deal with compressed video.  The VMS is expected to handle all transmission and decoding of video data.
* Time-synchronization of multiple video streams: The decoded video data frames that the VMS provides to the ImExTk DLL originate from multiple RTP streams.  It is the VMS’s responsibility to perform time-based synchronization between these streams so that the video frames from each stream are rendered together at the appropriate time.
