1. [Get RenderDoc](https://renderdoc.org/builds)
1. [Enable `DEBUG_NV2A_GL`](https://github.com/mborgerson/xemu/blob/master/hw/xbox/nv2a/debug.h#L40)
1. Instrument xemu w/ RenderDoc in-app API commands to capture frames by building with `--enable-renderdoc`:
   `build.sh --debug --enable-renderdoc`
