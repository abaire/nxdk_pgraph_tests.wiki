QEMU (and xemu, by extension) provides support for [runtime TCG plugins](https://www.qemu.org/docs/master/devel/tcg-plugins.html) that may be used to interact with the virtual machine.

This is particularly useful for inspection of rare events where use of XBDM conditional breakpoints would be performance prohibitive.

[xemu-plugin-wait-trace](https://github.com/abaire/xemu-plugin-wait-trace) is an example plugin that may be used to monitor interactions with various kernel level wait functions (e.g., `KeWaitForSingleObject `). This is paired with a [xemu extension](https://github.com/abaire/xemu/tree/debug/adds_plugin_debug_monitor_interaction) that adds a "plugin" command to the debug monitor, allowing user interaction with the running plugin. 