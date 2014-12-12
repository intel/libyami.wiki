### In Progress Features
* VP8 encoder
* JPEG encoder
* Unify encode input frame and decode output frame (transcoding)

### Supported Feature
 * decode: h264, vp8, jpeg, vp9
 * encode: h264
 * pure C language API wrapper
 * va drm backend support: 
  * by default: yami use X11 backend;  when there is no X server, yami falls back using DRM backend automatically.
  * With “--disable-x11” configure option, libyami and yamidecode (test) can be built without X11. https://github.com/halleyzhao/yami-share/blob/master/yamidecode-wo-x11.png
 * tests: h264/vp8/jpeg decode test; h264 encode test; c-api decoder/encoder test; v4l2 encoder test. 
  * video texture are supported for decode/render (TFP, DRM name and dma_buf)
  * camera input are supported for encode
  * Report fps in decode test, support decoding only test (skip rendering)
 * various fourcc/format support for encode input frame
 * V4L2 codec interface wrapper: it simulate V4L2 codec interface; supports either EGL/GLES or GLX.
   https://github.com/halleyzhao/yami-share/blob/master/Yami_V4L2_wrapper_for_Chrome.pdf
 * video frame can be exported as dma_buf, it renders well as texture
 * Basic transcoding support: encoder test accepts input data from decoder output
 * BAT Testscript: it supports one-run-for-all: with a folder including h264/vp8/jpeg/raw-ref,
   we can test them in one run. It serves as BAT (basic acceptance test) for pull request merge.

### TODO
 * test for: camera + jpegdec; camera+jpegdec+h264enc
 * coded buffer pool, support mmap of coded data
 * h264 decode optimization to avoid scan start code again for nalu input (use VideoDecodeBuffer.flag to indicate buffer type)
 * use getOutput(VideoFrameRawData* ...) in omx, then drop VideoRenderBuffer *getOutput()
 * support wayland platform
   * quick way, use yami exported frame as texture to draw in wayland/egl. RGBX format frames can be supported
   * add wayland display to VaapiDisplay, then:
     * yami can update a given wl_surface frame by frame
     * export video frame as wl_buffer, to give client more option on rendering
 * get hw aligned width/height after start()
 * B frame h264 encoder support
 * dma_buf support for encode input
 * use yami in ffmpeg
 * h265 decoder
 * legacy codec: mpeg2 decoder/encoder, vc1 decoder, mpeg4/h263 decoder/encoder
 * vasink on ubuntu