1. [Get RenderDoc](https://renderdoc.org/builds)
1. [Enable `DEBUG_NV2A_GL`](https://github.com/mborgerson/xemu/blob/master/hw/xbox/nv2a/debug.h#L40)
1. Instrument xemu w/ RenderDoc in-app API commands to capture frames by building with `--enable-renderdoc`:
   `build.sh --debug --enable-renderdoc`
1. Launch xemu from renderdoc and use [`F10` to capture guest frames](https://github.com/xemu-project/xemu/blob/7bfb7c85378f64f93556c365ea0cc18cb2181dc8/ui/xui/menubar.cc#L75). `F12` will capture host frames.

Note: When running a xemu development build on macOS you may need to launch the `qemu-system-i386` and set the `DYLD_FALLBACK_LIBRARY_PATH` environment variable to the `Contents/Libraries/arm64` subdirectory within the `xemu.app` bundle.