# RenderDoc

1. [Get RenderDoc](https://renderdoc.org/builds)
1. [Enable `DEBUG_NV2A_GL`](https://github.com/xemu-project/xemu/blob/24b4b99a543bdd47c3794b61559515e9effcd4d7/hw/xbox/nv2a/pgraph/gl/debug.h#L25) (you can do this via the `CFLAGS` environment variable when running build.sh in the next step; e.g., `CFLAGS="-DDEBUG_NV2A_GL=1"`)
1. Instrument xemu w/ RenderDoc in-app API commands to capture frames by building with `--enable-renderdoc`:
   `build.sh --debug --enable-renderdoc`
   
   **NOTE**: If you use a build without `--enable-renderdoc` (like any of the official automated xemu builds) RenderDoc will capture host
   frames (i.e., the xemu UI) rather than the guest frames (the Xbox draws). _If you would like to set up your own fork to build with
   RenderDoc, see [this branch of the abaire/xemu fork](https://github.com/abaire/xemu/tree/debug/build_abaire_work_branch). 

   **You may use the debug artifact from the [abaire/xemu releases page](https://github.com/abaire/xemu/releases) - 
   this is built without optimization and with signficant additional debugging functionality and performance is likely
   far below official xemu releases.**

1. Launch xemu from RenderDoc and use [`F10` to capture guest frames](https://github.com/xemu-project/xemu/blob/7bfb7c85378f64f93556c365ea0cc18cb2181dc8/ui/xui/menubar.cc#L75). You can hold `shift` while pressing `F10` to capture a series of five consecutive frames. You can hold `control` (`command` on macOS for xemu versions after [imgui 1.90.7 was merged](https://github.com/ocornut/imgui/releases/tag/v1.90.7)) while pressing `F10` to enable PGRAPH tracing for the captured frame(s); trace output will be written to the console and saved to your `xemu.log` file.

**WARNING - USE F10, NOT F12.** Using `F12` (printed by RenderDoc itself on the display overlay) or the RenderDoc UI to trigger a capture will capture host frames (xemu UI) and is rarely useful. You can verify that you've properly captured guest frames by searching for "NV097" in the left pane of your RenderDoc capture. If there are no, or very few, results found, you probably hit the wrong button.

**NOTE**: If you think you may need to share a RenderDoc capture in order to get help debugging, make sure you use OpenGL rather than Vulkan. Vulkan captures may only be opened on a machine with the same hardware as the original host.

## Viewing nv2a trace messages along with a frame capture

Hold down the `control` key (`command` on macOS) while pressing `F10` to cause nv2a trace messages to be written for the duration of the RenderDoc frame capture when pressing the `F11` key. You may need to start RenderDoc from a command line in order to see the log. E.g., on macOS/Linux you'd do something like `qrenderdoc | tee /some/path/to/a/file.txt` to start RenderDoc and write captured output to a file at `/some/path/to/a/file.txt` (change that part to a real path first)/

# macOS
When running a xemu development build on macOS you will need to launch the `qemu-system-i386` binary directly and set the `DYLD_FALLBACK_LIBRARY_PATH` environment variable to the `Contents/Libraries/arm64` subdirectory within the `xemu.app` bundle.

This may be done via the "Launch Application" pane within RenderDoc.

1. Set `Executable Path` to the `qemu-system-i386` path. E.g., `/development/xbox/xemu/build/qemu-system-i386`
1. Set `Environment Variables` to specify `DYLD_FALLBACK_LIBRARY_PATH`. E.g., `DYLD_FALLBACK_LIBRARY_PATH` `Set` `/development/xbox/xemu/dist/xemu.app/Contents/Libraries/arm64`
1. Set `Command-line Arguments` to pass xemu arguments as required. E.g., `-s -dvd_path /tests/spotlight_test.iso`

# Debugging the shader with [nv2a_vsh_debug](https://github.com/abaire/nv2a_vsh_debug)

1. Capture a frame as normal (see above), go to the "Pipeline State" view for the draw of interest, click on the "VS" (vertex shader) stage and save the shader to a file. E.g., `~/xbox_game_shader.vsh`
2. Within the "VS" viewer, under the "Uniforms and UBOs" pane, click the arrow under the "Go" column for the "Uniforms" header. In the resultant pane, click the save button and save the uniforms as a CSV file.

    *__Note__* you may need to click the "Show Empty Items" button at the top of the "Pipeline State" pane to get the "Uniforms" to show up.
3. Go to the "Mesh Viewer" for the draw and save the values as a CSV file.

    *__Note__* It is important that you click within the `VS Input` window before saving. It is not always clear which values will be exported. You can validate that the correct values were emitted by looking at the first line of the CSV file. It should have things like `v0.x` and not things like `gl_Position.x`.
4. Run `nv2adbg` and pass the mesh and constants

    `nv2adbg xbox_game_shader.vsh --renderdoc-mesh xbox_game_mesh.csv --renderdoc-constants xbox_game_uniforms.csv`


# Debugging Vulkan

Enable the Vulkan debug extensions by adding `validation_layers = true` to the `[display.vulkan]` section of your `xemu.toml` file before running under RenderDoc.