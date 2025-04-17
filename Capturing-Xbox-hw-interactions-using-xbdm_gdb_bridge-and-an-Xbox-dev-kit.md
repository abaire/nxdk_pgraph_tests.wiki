The [xbdm_gdb_bridge](https://github.com/abaire/xbdm_gdb_bridge) tool provides a mechanism to capture interactions between a program and Xbox hardware. This can be useful as a comparison when debugging emulator issues.

1. Install [xbdm_gdb_bridge](https://github.com/abaire/xbdm_gdb_bridge)
1. Run the Xbox program you would like to debug
1. Connect to XBDM using `xbdm_gdb_bridge` in shell mode

    `xbdm_gdb_bridge <my_xbox_ip_address> -s`
1. Attach the debugger using the `/attach` command
1. Initialize the debug tool injector by running the `@bootstrap` command

Then either:
1. Use the `trace` command to initialize and capture one or more frames. See `help trace` for configuration.

or
1. Initialize the tracer by running the `$init` command. See `help $init` for configuration.
1. Use the `$stepflip` command to step forward frames to just before the state to be captured.
1. Use the `$trace` command to capture one or more frames. See `help $trace` for info on selecting save path and frame count.

