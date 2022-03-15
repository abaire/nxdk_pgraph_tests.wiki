Rough notes:

# Configuring high level behavior - `NV097_SET_COMBINER_CONTROL`
* Up to 8 stages can be enabled using the `NV097_SET_COMBINER_CONTROL_ITERATION_COUNT` portion.
* Whether the `C0` and `C1` constants are set for each stage or shared across all stages can be controlled via `NV097_SET_COMBINER_CONTROL_FACTOR0` and `NV097_SET_COMBINER_CONTROL_FACTOR1` respectively.
* The behavior of the `MUX` operation (whether it looks at the most significant or least significant byte of `R0`'s alpha component to choose between the `CD` or `AB` product) can be set via the `NV097_SET_COMBINER_CONTROL_MUX_SELECT` portion.

# Setting `C0` and `C1` registers

The constant registers are populated via `NV097_SET_COMBINER_FACTOR0` and `NV097_SET_COMBINER_FACTOR1`, each of which takes 1 `DWORD` value specifying ARGB. If the appropriate flags are set via `NV097_SET_COMBINER_CONTROL`, each programmable stage can use a unique value of `C0` and/or `C1` by setting subsequent command indices.

E.g., to set the value of `C1` for stage 2, you'd set `NV097_SET_COMBINER_FACTOR1 + (4 * 2)`.

The two values used in the final combiner may also be set with `NV097_SET_SPECULAR_FOG_FACTOR` (passing both `C0` and `C1`).

# 8 programmable stages

The programmable stages are split into two portions, one addressing the color (`RGB`) channels and the other the alpha (`A`) channel. Each portion is also split into an input definition and an output definition, describing how various values map into and out of the combiner equation:

```
AB = (A * B) or (A dot B)
CD = (C * D) or (C dot D)
MUX_SUM = (AB_DEST + CD_DEST) or (select between AB and CD, see MUX_SUM explanation)
```

## Defining inputs

Inputs are defined via `NV097_SET_COMBINER_COLOR_ICW` and `NV097_SET_COMBINER_ALPHA_ICW` for RGB and alpha, respectively. The input definition sets how `A`, `B`, `C`, and `D` are populated, values are defined from the following set and their behavior may be modified through additional flags. The `V0`, `V1`, and `T*` registers will initially be populated with the output of the vertex shader (or fixed function pipeline if a shader is not used), but may be modified if used as the output target of earlier programmable stages.

Input registers:
```
ZERO    // Set all components to 0
C0      // the value of the `NV097_SET_COMBINER_FACTOR0` for this stage
C1      // the value of the `NV097_SET_COMBINER_FACTOR1` for this stage
FOG     // the fog coordinate from the vertex shader/fixed function pipeline
V0      // the diffuse color
V1      // the specular color
T0...T3 // the texture color for the given texture binding
R0      // temporary register 0
R1      // temporary register 1
```

Input modifiers:
```
UNSIGNED_IDENTITY,  // max(0, x)          (Also usable in the final combiner stage)
UNSIGNED_INVERT,    // 1 - max(0, x)      (Also usable in the final combiner stage)
EXPAND_NORMAL,      // 2 * max(0, x) - 1
EXPAND_NEGATE,      // 1 - 2 * max(0, x)
HALFBIAS_NORMAL,    // max(0, x) - 0.5
HALFBIAS_NEGATE,    // 0.5 - max(0, x)
SIGNED_IDENTITY,    // x
SIGNED_NEGATE,      // -x
```

## Defining outputs

Outputs are specified with `NV097_SET_COMBINER_COLOR_OCW` and `NV097_SET_COMBINER_ALPHA_OCW` for RGB and alpha respectively. The output definition determines where `AB`, `CD`, and `MUX_SUM` are stored, or if they're discarded. Like inputs, values may have modifiers applied to them, and each of the three operations can be selected from two options:

* `AB` can either be `A` component-wise multiplied by `B` or the dot product of `A` and `B`.
* `CD` has the same pair of options.
* `MUX_SUM` can either be the sum of `AB` and `CD` or a selection of one or the other ("mux" mode). Mux mode behavior is dictated by the `NV097_SET_COMBINER_CONTROL_MUX_SELECT` portion of `NV097_SET_COMBINER_CONTROL` and either uses the most significant bit of `R0.a` or the least significant to use `CD`. E.g., if set to MSB with R0.a's high bit set to 1, `CD` will be used. If the high bit is 0, `AB` will be used. LSB mode works the same way, but examines the least significant bit of `R0.a`.


Output registers:
```
DISCARD // Discard the value entirely.
V0      // Set the diffuse color.
V1      // Set the specular color.
T0...T3 // Set the texture color for the given binding.
R0      // Set the R0 register.
R1      // Set the R1 register.
```

Note that R0 may be used as the final output if it is not modified by any subsequent stages and the final combiner stage is set to all 0's.

Output modifiers:
```
IDENTITY          // x
BIAS              // (x - 0.5)
SHIFT_LEFT_1      // (x * 2)
SHIFT_LEFT_1_BIAS // ((x - 0.5) * 2)
SHIFT_LEFT_2      // (x * 4)
SHIFT_RIGHT_1     // (x / 2)
```


# The final combiner stage

After the programmable stages, there is an optional final stage that determines the actual color of the fragment. If all parameters of the final combiner are set to 0, the R0 value will be used as the output.

The final combiner inputs are used in the following equations:
```
EFProd = E * F
SpecularR0Sum = V0 + R0

out.RGB = D + A * B + (1 - A) * C
out.A = G.A

// Represented in GLSL:
ef_prod = E * F;
specular_r0_sum = V0 + R0;

out.rgb = D.rgb + mix(C.rgb, B.rgb, A.rgb);
out.a = G.a;
```

`A`, `B`, `C`, and `D` are set with `NV097_SET_COMBINER_SPECULAR_FOG_CW0`.
`E`, `F`, `G` and flags modifying certain special inputs (see below) are set with `NV097_SET_COMBINER_SPECULAR_FOG_CW1`.

    SRC_SPEC_R0_SUM,  // Specular + R1
    SRC_EF_PROD,      // Combiner param E * F

Note that these special inputs may only be used as the `A`, `B`, `C`, and `D` inputs. Attempting to set them in `E` or `F` will result in an exception.

Inputs are the same as the programmable stage with the addition of two special inputs:
```
SPEC_R0_SUM,  // V1 + R0
EF_PROD,      // Final combiner parameter E * F
```

The `UNSIGNED_IDENTITY` and `UNSIGNED_INVERT` input modifiers may also be used in the final combiner stage.

## Modifier flags
`NV097_SET_COMBINER_SPECULAR_FOG_CW1` also specifies three flags that modify the `SPEC_R0_SUM` input:

* specular_add_invert_r0 - Uses (1 - `R0`) in the `SPEC_R0_SUM` calculation.
* specular_add_invert_v1 - Uses (1 - `V1`) in the `SPEC_R0_SUM` calculation.
* specular_clamp - Clamps `SPEC_R0_SUM` to the range [0, 1]
