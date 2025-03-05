# RenderDoc

1. [Get RenderDoc](https://renderdoc.org/builds)
1. [Enable `DEBUG_NV2A_GL`](https://github.com/mborgerson/xemu/blob/master/hw/xbox/nv2a/debug.h#L40)
1. Instrument xemu w/ RenderDoc in-app API commands to capture frames by building with `--enable-renderdoc`:
   `build.sh --debug --enable-renderdoc`
1. Launch xemu from renderdoc and use [`F10` to capture guest frames](https://github.com/xemu-project/xemu/blob/7bfb7c85378f64f93556c365ea0cc18cb2181dc8/ui/xui/menubar.cc#L75). `F12` will capture host frames.

# macOS
When running a xemu development build on macOS you will need to launch the `qemu-system-i386` binary directly and set the `DYLD_FALLBACK_LIBRARY_PATH` environment variable to the `Contents/Libraries/arm64` subdirectory within the `xemu.app` bundle.

This may be done via the "Launch Application" pane within RenderDoc.

1. Set `Executable Path` to the `qemu-system-i386` path. E.g., `/development/xbox/xemu/build/qemu-system-i386`
1. Set `Environment Variables` to specify `DYLD_FALLBACK_LIBRARY_PATH`. E.g., `DYLD_FALLBACK_LIBRARY_PATH` `Set` `/development/xbox/xemu/dist/xemu.app/Contents/Libraries/arm64`
1. Set `Command-line Arguments` to pass xemu arguments as required. E.g., `-s -dvd_path /tests/spotlight_test.iso`