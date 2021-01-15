# Overview

## C Interface
The programming interface is in 'C', however, it has a object-oriented design. As such, this document discusses classes and class methods, but the actual functional interface is just C, and function parameters are used to explicitly pass object handles.

## Naming Conventions
All functions in this interface are prefixed with "pelco_imextk_" and use lower case '_'-separated naming, e.g., pelco_imextk_create_view_generator. (Although, for brevity, they may be referred to without prefix within this documentation.) Functions with the extra prefix, "gl_", (e.g., "pelco_imextk_gl_create_context") have special opengl requirements as described in the next section.

All types are prefixed with PelcoImextk_, start with a capital, and use CamelCase, e.g., PelcoImextk_ViewGen

All constant values are prefixed with PelcoImextk_, start with a 'k', and use CamelCase, e.g., PelcoImextk_kInvalidViewGen

## OpenGL Usage
This library makes use of OpenGL. As such, certain calls in this interface must be called in an OpenGL context. (All such functions are identified with the extra prefix "gl_", e.g., "pelco_imextk_gl_create_context") Upon calling any of these functions, the following must be true:

* The caller must have created an OpenGL context, and selected that context into the calling thread.
* All calls made on a given OpenGL context must be made on the same thread (typically the main UI thread).

Note: the main reason that construction/selection of OpenGL contexts has been left to the caller, is that those operations are GUI-framework-specific, whereas this library is indended to be cross-platform. For Windows, the wgl library makes this very simple though: the only functions required are, wglCreateContext, wglMakeCurrent(context).

## Thread Safety
As mentioned in the previous section, Opengl functions have special thread-safety requirements. All other functions (those without the gl_ prefix) are multi-thread-safe, and can be called by any thread regardless of, or without, a currently selected OpenGL context.

# Theory of Operation
Each Optera camera produces a number of related streams, which the application software (hereafter referred to as the VMS) will decode and pass to the ImExTk DLL in order to generate one or more views. To accomplish this, the VMS software must create at least one instance of each of three classes defined by the ImExTk API: **Context**, **VideoStream**, and **ViewGenerator**.

For each camera, the VMS software creates one Context object. It then creates one VideoStream object for each of the camera's streams. Finally, it creates one ViewGenerator object for each independent view that it wants to display. For example, it might create one or two immersive views to allow zoomed-in views of specific portions of the scene, and it might also crate a panoramic view to provide situational awareness over the whole scene. VideoStream and ViewGenerator objects are each associated with a Context object, which is how camera streams and views of those streams are associated with each other within the ImExTk.

Video frames are streamed into the ImExTk via the corresponding VideoStream objects. Each ViewGenerator combines all of the streams in its Context into a single de-warped view, that can be controlled (virtual PTZ) independently of other ViewGenerator objects.

Once objects are constructed, the application's playback loop should be as follows:

1. For one or more VideoStream objects:
    1. select the corresponding opengl context (which may be the same for all VideoStreams in a group)
    2. "Push" a new frame to the VideoStream. (This is covered in more depth in the VideoStream class documentation)
2. For each ViewGenerator:
    1. select the corresponding opengl context.
    2. Call 'render' on each of the ViewGenerator objects within the set.

Typically, all VideoStreams in a group will be updated together, as a time-synchronized set, but that's not required. If only some of of the VideoStreams are updated, then the previous frame from the remaining VideoStream objects will continue to be shown. This might cause some temporal discontinuity affects across the resulting, combined view, but if nothing is changing within the scene, then the effect may not even be noticable.

# Class-level Documentation
## Context
A Context is the ImExTk object that binds together one or more VideoStreams with one or more ViewGenerators. All VideoStream and ViewGenerator objects that are constructed using the same Context handle will constitute a group, such that the ViewGenerators in the the group will create views from the video frame data of all of the VideoStreams in the group.

This has an important relationship with OpenGl contexts. The opengl context used to create a ImExTk Context must share opengl resources with the opengl context used by the corresponding VideoStream and ViewGenerator objects. If only one view is required for a given camera, then only one opengl context is required. However, multiple opengl contexts may be created with shared resources, so that multiple, independent ViewGenerators can view the data from a single set of VideoStreams, with video data being copied to the GPU just once. The PanomersiveViewer application that accompanies this toolkit provides an example of exactly that type of setup.

## VideoStream
Each VideoStream object represents a single video stream from a Pelco Optera camera. As an Optera camera can produce multiple video streams, each showing a different subset of the cameras overall field of view, the VMS software will typically need to create multiple VideoStream objects for a single camera. These are associated with each other via a common Context object (and of course the corresponding opengl context as discussed in the previous section).

VideoStreams are used to update GPU memory for an opengl context, and then ViewGenerator(s) in the same context (or in a resource-sharing context) can use that data to to render different views.

Frames are passed to VideoStream objects by way of frame buffers that are provided by the VideoStream object. The VMS software first requests a pointer to a buffer, which it can then copy video data into. (For the most efficient implementation, the VMS software can decode directly into this memory location.) When the VMS software is ready to "push" a frame, it does so by returning the buffer pointer back to the VideoStream object. Note that returning a frame buffer is itself a quick operation, but it triggers a background DMA transfer to the GPU which can take some time. Synchronization is achieved by blocking on the call to get the next frame buffer until a buffer is free.

Upon construction of a VideoStream object, the number of frame buffers can be specified. This is typically set to at least 2 so that the VMS software can decode (or copy) into one or more frame buffers while a previou frame buffer is being copied into the GPU.

Multi-threading node: While it is ok (and expected) to write to a frame buffer with a background thread, the calling application must both get and return frame buffers using a single thread -- the same thread as all other associated opengl operations. The demo application provides an example implementation for how safely acquire and release frame buffers on the opengl thread, but use them on another thread (the libvlc decoding thread).

## ViewGenerator
ViewGenerator objects are used to combine one or more video streams from a Pelco Optera camera into a single, de-warped view. Virtual PTZ commands can be made on ViewGenerator objects in order to control how the view is generated.

Multiple ViewGenerator objects may be constructed in order to provide multiple, independent views of one or more cameras.

ViewGenerators have two rendering modes: direct and framebuffer. In direct mode, rendering is done directly to the display via the opengl context. In framebuffer mode, the caller passes in a pointer to a memory buffer that the ViewGenerator will render into.

Different types of ViewGenerator can be constructed to provide different types of de-warped views. Currently two types are supported: Panoramic (situational awareness) and Immersive, where only the latter supports virtual PTZ commands.