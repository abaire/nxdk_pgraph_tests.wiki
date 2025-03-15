Use `nvcompress` from https://developer.nvidia.com/gpu-accelerated-texture-compression to create files from PNG sources.

```
nvcompress -alpha -bc1a plasma_alpha.png && mv plasma_alpha.dds plasma_alpha_dxt1.dds
nvcompress -alpha -bc2 plasma_alpha.png && mv plasma_alpha.dds plasma_alpha_dxt3.dds
nvcompress -alpha -bc3 plasma_alpha.png && mv plasma_alpha.dds plasma_alpha_dxt5.dds
```
