Rough notes:

# 8 programmable stages

The programmable stages are split into two portions, one addressing the color (`RGB`) channels and the other the alpha (`A`) channel.

## Configuring high level behavior - `NV097_SET_COMBINER_CONTROL`
* Up to 8 stages can be enabled using the `NV097_SET_COMBINER_CONTROL_ITERATION_COUNT` portion.
* Whether the `C0` and `C1` constants are set for each stage or shared across all stages can be controlled via `NV097_SET_COMBINER_CONTROL_FACTOR0` and `NV097_SET_COMBINER_CONTROL_FACTOR1` respectively.
* The behavior of the `MUX` operation (whether it looks at the most significant or least significant byte of `R0`'s alpha component to choose between the `CD` or `AB` product) can be set via the `NV097_SET_COMBINER_CONTROL_MUX_SELECT` portion.

## Setting `C0` and `C1`

The constant registers are populated via `NV097_SET_COMBINER_FACTOR0` and `NV097_SET_COMBINER_FACTOR1`, each of which takes 1 float value. If the appropriate flags are set via `NV097_SET_COMBINER_CONTROL`, each programmable stage can use a unique value of `C0` and/or `C1` by setting subsequent command indices.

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