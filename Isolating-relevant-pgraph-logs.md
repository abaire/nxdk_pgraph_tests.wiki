You can use the [`nv2a_debugger`](https://github.com/abaire/xemu/tree/nv2a_debugger) branch from [abaire/xemu](https://github.com/abaire/xemu) to capture per-frame pgraph output.

1. Enable nv2a debug output in [`debug.h`](https://github.com/mborgerson/xemu/blob/3fd15218c76cedd89496db637c7ef5369ef35a63/hw/xbox/nv2a/debug.h#L32). This will make playback dramatically slower, so it should only be enabled for debugging purposes.
1. Rebuild xemu by running build.sh with the `--debug` flag.
1. Run the game up to the point where some interesting event occurs.
1. Use the debugger "step frame" button to pause execution.
1. Enable nv2a tracing via the monitor [as seen here](https://xemu.app/docs/dev/debug/guest/#tracing). The `nv2a_debugger` branch binds F9 to toggle nv2a tracing on and off.
1. Clear out whatever you're using to capture the log (if you're capturing to a file, you can probably `echo "" > the_file_you_are_piping_to`, if you're just echoing to the console, clear your scrollback buffer)
1. Use the debugger "step frame" button to step forward a frame.
1. Close xemu (or step more frames as desired.

Note that a lot of the nv2a hardware state is carried over across frames and DirectX generally tries to minimize updating state, so it's possible that you will need to start capturing a ways before the event of interest in order to get the full state.
It may also be useful to hit the "invalidate shader cache" button in the debugger before stepping forward. This will cause xemu to rebuild and log the content of the OpenGL shaders being used to render the frame and can give more insight into the state of the nv2a hardware.