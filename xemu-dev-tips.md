# Cross compiling from WSL and profiling with Superluminal on Windows 11

By default the xemu docker image uses GCC, requiring a second pass to extract DWARF symbols and convert them to a PDB usable with Windows tools. In practice this does not appear to work reliably, for me `cv2pdb` always produces an 11k invalid PDB file.

Luckily xemu provides an LLVM-based image that can be used to produce PDB files directly. Here is the helper script I use to invoke this:

```bash
#!/usr/bin/env bash

cd -- "$( dirname -- "${BASH_SOURCE[0]}" )" &> /dev/null

win_path=$(wslpath -m "$PWD/xemu")

# Define flags as an array for better readability
custom_cflags=(
    "-g"
    "-gcodeview"
    "-DDEBUG_NV2A=0"
    "-DDEBUG_NV2A_GL=1"
    "-DSTREAM_GL_DEBUG_MESSAGES=1"
    "-fno-omit-frame-pointer"
    "-ffile-prefix-map=/xemu=${win_path}"
)

custom_ldflags="-Wl,-pdb="

docker run --rm -v "$PWD/xemu:/xemu" -w /xemu \
       -e CCACHE_DIR=/xemu/ccache \
       -e CROSSPREFIX=x86_64-w64-mingw32.static- \
       -e CROSSAR=x86_64-w64-mingw32.static-ar \
       -e CFLAGS="${custom_cflags[*]}" \
       -e CXXFLAGS="${custom_cflags[*]}" \
       -e LDFLAGS="${custom_ldflags}" \
    ghcr.io/xemu-project/xemu-win64-toolchain-llvm:latest \
    ./build.sh \
    --debug \
    -p win64-cross \
    -j 16 \
    --enable-renderdoc
```

This also uses wslpath to patch the PDB source file references to the WSL location.

Note that this build explicitly produces an x86_64 binary (see the `CROSSPREFIX` and `CROSSAR` env vars). If you want aarch64 it will need adjustment. See the xemu GitHub build workflow for appropriate settings.

## Automatically installing the binary elsewhere
It may also be useful to copy the PDB and xemu files to some working directory in Windows:

```bash

# Append after the docker invocation above

if [[ -e xemu/dist/xemu.exe ]]; then
  cp xemu/dist/xemu.exe /mnt/e/games/xemu/xemu-dev.exe
fi

if [[ -e xemu/build/qemu-system-i386w.pdb ]]; then
  cp xemu/build/qemu-system-i386w.pdb /mnt/e/games/xemu/xemu-dev.pdb
fi
```

# Developing on Windows using CLion

See https://github.com/abaire/xemu-clion-wsl-shim