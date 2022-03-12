Rough notes:

# 8 programmable stages

The programmable stages are split into two portions, one addressing the color (`RGB`) channels and the other the alpha (`A`) channel. Each portion is also split into an input definition and an output definition, describing how various values map into the combiner equation:

```
AB_DEST = A * B
CD_DEST = C * D
MUX_SUM = AB_DEST + CD_DEST
```

```
mux_sum.rgb = clamp(vec3(((max(t0.rgb, 0.0) * (1.0 - clamp(vec4(0.0).rgb, 0.0, 1.0))) + (max(vec4(0.0).rgb, 0.0) * max(vec4(0.0).rgb, 0.0)))), -1.0, 1.0);
r0.rgb = mux_sum.rgb;
mux_sum.a = clamp((((max(t0.a, 0.0) * (1.0 - clamp(vec4(0.0).b, 0.0, 1.0))) + (max(vec4(0.0).b, 0.0) * max(vec4(0.0).b, 0.0)))), -1.0, 1.0);
r0.a = mux_sum.a;

```

Input registers:
```
ZERO - Set to 0
C0 - the value of the Factor0 constant for this stage
C1 - the value of the Factor1 constant for this stage
Fog - the fog coordinate
V0 - the diffuse color
V1 - the specular color
T0 - T3 - the texture color
R0 - temporary register 0
R1 - temporary register 1
```

Input modifiers:
```
UNSIGNED_IDENTITY,  // max(0,x)         OK for final combiner
UNSIGNED_INVERT,    // 1 - max(0,x)     OK for final combiner
EXPAND_NORMAL,      // 2*max(0,x) - 1   invalid for final combiner
EXPAND_NEGATE,      // 1 - 2*max(0,x)   invalid for final combiner
HALFBIAS_NORMAL,    // max(0,x) - 1/2   invalid for final combiner
HALFBIAS_NEGATE,    // 1/2 - max(0,x)   invalid for final combiner
SIGNED_IDENTITY,    // x                invalid for final combiner
SIGNED_NEGATE,      // -x               invalid for final combiner
```

Output registers:
```
Discard
V0 (diffuse)
V1 (specular)
T0-T3 (texture N)
R0 (register 0 or final output depending on final combiner stage setup)
R1
```

Output modifiers:
```
IDENTITY: x
BIAS (x - 0.5)
SHIFT_LEFT_1: (x * 2)
SHIFT_LEFT_1_BIAS: ((x - 0.5) * 2)
SHIFT_LEFT_2: (x * 4)
SHIFT_RIGHT_1: (x / 2)
```

## Configuring high level behavior - `NV097_SET_COMBINER_CONTROL`
* Up to 8 stages can be enabled using the `NV097_SET_COMBINER_CONTROL_ITERATION_COUNT` portion.
* Whether the `C0` and `C1` constants are set for each stage or shared across all stages can be controlled via `NV097_SET_COMBINER_CONTROL_FACTOR0` and `NV097_SET_COMBINER_CONTROL_FACTOR1` respectively.
* The behavior of the `MUX` operation (whether it looks at the most significant or least significant byte of `R0`'s alpha component to choose between the `CD` or `AB` product) can be set via the `NV097_SET_COMBINER_CONTROL_MUX_SELECT` portion.

## Setting `C0` and `C1`

The constant registers are populated via `NV097_SET_COMBINER_FACTOR0` and `NV097_SET_COMBINER_FACTOR1`, each of which takes 1 `DWORD` value specifying ARGB. If the appropriate flags are set via `NV097_SET_COMBINER_CONTROL`, each programmable stage can use a unique value of `C0` and/or `C1` by setting subsequent command indices.

E.g., to set the value of `C1` for stage 2, you'd set `NV097_SET_COMBINER_FACTOR1 + (4 * 2)`.

# 1 final combiner stage

The final combiner equation is:

```
EFProd = E * F

out.RGB = D + A * B + (1 - A) * C
out.A = G.A
```

In GLSL:
```
ef_prod = E * F;

out.rgb = D.rgb + mix(C.rgb, B.rgb, A.rgb);
out.a = G.a;
```

Note: Setting all of the parameters to the final stage to 0 will cause the `R0` value of the last active programmable stage to be used.

`NV097_SET_COMBINER_SPECULAR_FOG_CW0`, `NV097_SET_COMBINER_SPECULAR_FOG_CW1`