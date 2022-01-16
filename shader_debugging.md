Raw notes on xemu shader debugging:

xemu generates glsl shaders to emulate the behavior of the nv2a hardware, both the fixed function pipeline and any custom shaders implemented by games. 

# Vertex shaders

## Fixed function pipeline or custom?
You can determine which shader is in use at a given time by looking for [NV097_SET_TRANSFORM_EXECUTION_MODE](https://github.com/mborgerson/xemu/blob/3fd15218c76cedd89496db637c7ef5369ef35a63/hw/xbox/nv2a/nv2a_regs.h#L1189) in the logs. When using the fixed function pipeline, the low 3 bits will be set to `0`, when using a custom shader it will be `2`.

### Custom shaders

xemu generates glsl code to emulate the assembly instructions available in the DirectX 

#### Input

The `v0` to `v12` vectors hold information about the incoming vertex. The values they represent are in [this set of `#define`s](https://github.com/mborgerson/xemu/blob/3fd15218c76cedd89496db637c7ef5369ef35a63/hw/xbox/nv2a/nv2a_regs.h#L1351):

0. Position
1. Weight
2. Normal
3. Diffuse
4. Specular
5. Fog
6. Point size
7. Back diffuse
8. Back specular
9. Texture 0 coordinates
10. Texture 1 coordinates
11. Texture 2 coordinates
12. Texture 3 coordinates

### Registers

There are 12 temporary registers (`r0`...`r11`) plus a special shadow register (`r12`) for the `oPos` (output position)

There are 192 constants, populated via a combination of [`NV097_SET_TRANSFORM_CONSTANT_LOAD`](https://github.com/mborgerson/xemu/blob/3fd15218c76cedd89496db637c7ef5369ef35a63/hw/xbox/nv2a/nv2a_regs.h#L1195) and [`NV097_SET_TRANSFORM_CONSTANT`](https://github.com/mborgerson/xemu/blob/3fd15218c76cedd89496db637c7ef5369ef35a63/hw/xbox/nv2a/nv2a_regs.h#L1021).

### Links
* [nVidia's description of the vertex shaders in DirectX8](https://developer.download.nvidia.com/assets/gamedev/docs/NVidiaVertexShadersIntro.pdf)
* [Overview of the OpenGL vertex program extension that is closely related to the nv2a hardware implementation](https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_vertex_program.txt)
* [Description of the combiner behavior that seems likely to be similar to the nv2a hardware implementation](https://www.khronos.org/registry/OpenGL/extensions/NV/NV_register_combiners.txt)
* [General overview of the nVidia GPU architecture](https://envytools.readthedocs.io/en/latest/hw/intro.html)