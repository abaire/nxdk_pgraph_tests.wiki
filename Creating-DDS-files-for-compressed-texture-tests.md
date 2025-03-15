Use `nvcompress` from https://developer.nvidia.com/gpu-accelerated-texture-compression to create files from PNG sources.

```
nvcompress -alpha plasma_alpha.png -bc1a && mv plasma_alpha.dds plasma_alpha_dxt1.dds
nvcompress -alpha plasma_alpha.png -bc2 && mv plasma_alpha.dds plasma_alpha_dxt3.dds
nvcompress -alpha plasma_alpha.png -bc3 && mv plasma_alpha.dds plasma_alpha_dxt5.dds
```
