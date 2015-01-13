## FFmpeg support
we created patches to enable FFmpeg use libyami for h264 decoder, and created an example player for ffmpeg-yami; especially on rendering the video frame as texture:
https://github.com/01org/player-ffmpeg-yami

## OpenMAX-IL support
We support omx in an inefficient way (copy raw video frame) now, the next is to enable EGLImage/dma_buf in this stack.
* https://github.com/01org/omxil_core
* https://github.com/01org/omx_comp
* https://github.com/01org/gst-omx
* Test libyami with gst-omx: https://github.com/01org/gst-omx/wiki 

## Wayland support
We did a lot to support Wayland before:
* add Wayland platform support in libva and driver, does hack to copy wayland-drm protocol from mesa/egl
* add Wayland platform in middleware, gstreamer-vaapi for example

the defects are:
* so far, only plain rendering is supported: wl_surface_attach/wl_surface_damage; texture video rendering is still a gap
* the shared wl_display/wl_window/wl_event_queue are complex and problematic

it should be much easier with dma_buf.
We needn't do anything special for native window system in either vaapi driver or codec library. with dma_buf handle exported, application can draw the video frame (dma_buf) by EGL/GLES, EGL handle native window system automatically(including wrap it into a wl_buffer internally).

## GStreamer Support
We usually do a lot on hw video buffer sharing in GStreamer, hw video buffer are platform dependent, but the framework requires to wrap them in a generic way. we do a lot in decoder to wrap a platform dependent handle into a subclass of base video buffer, then unwrap it in video sink. and tries best to hide hw detail when a sw component request to access the frame data.

it becomes simple when hw codec support dma_buf, since dma_buf is Linux generic. it is possible that hw video become not the 2nd class citizen any more. we don't need additional wrapper in decoder side, and we don't need a special video sink for each hw video type.

## dma_buf rendering for legacy support
in the above ideas, we usually consider EGL/GLES rendering context, how about legacy usage? it is simple as well. DRI3 protocol support dma_buf, it means a dma_buf handle can be sent to server for window update. Keith said mesa is using it, and on server side glamor handle the dma_buf. the remaining gap is that YUV buffer hasn't been supported yet, but not hard to add it.
