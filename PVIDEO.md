The nv2a supports an overlay via the PVIDEO subsystem. 

Raw notes:

* Populated from one of two buffers (buffer 0 and buffer 1). It appears that they may not be enabled at the same time, so this is effectively just a double buffer.
  * It appears that the buffers are always sized to match the full screen for the current video mode. This means that the pitch element of `NV_PVIDEO_FORMAT` should be based on the buffer size rather than the configured input region.
* Configured via a number of registers, many of which are two element arrays (e.g., `NV_PVIDEO_FORMAT` and `NV_PVIDEO_FORMAT + 0x04` configure buffer 0 and buffer 1 respectively)
* The input region of the buffer and the output region of the overlay are entirely independent.
  * The input region's offset is specified via fixed point values. 
    * X is `a`.4 fixed point (where `a` is something <= 12, more investigation needed)
    * Y is `b`.3 fixed point (where `b` is something <= 13, more investigation needed)
  * The input region's size must be a multiple of 2, with each texel being 2x1 pixels in size (at least for `NV_PVIDEO_FORMAT_COLOR_LE_CR8YB8CB8YA8`)
  * When the output region is larger than the input, remaining space is clamped to the last input value.
* Optionally color keyed

## Debugging with xemu

PVIDEO interaction is generally accomplished through writes to the PVIDEO control addresses. You can enable nv2a register write traces in the debug monitor using `trace-event nv2a_reg_write on`, capture what you're interested in and then post-process the log to discard any lines that don't include `PVIDEO`. Use `trace-event nv2a_reg_write off` to disable tracing.
  * Color key does not utilize alpha
  * NOTE: If attempting to composite onto imagery rendered via the 3D pipeline, alpha blending should generally be disabled.