# AntKernels binary distribution

This repository hosts SHA-256-verified precompiled binary release assets for Desert Ant Labs on-device kernels.

## Release assets

Precompiled binaries are published on the GitHub Releases page and are not checked into git. Public SDK packages in [Desert-Ant-Labs/desert-ant-core](https://github.com/Desert-Ant-Labs/desert-ant-core) pin each release asset by URL and SHA-256 checksum.

- Apple platforms: `AntKernels.xcframework.zip` (macOS, iOS, and iOS Simulator slices with precompiled Metal libraries)
- Linux and Windows: static kernel libraries and public C ABI headers
- NVIDIA GPUs: precompiled `libantcuda.so` and `antcuda_llm.dll`

## License

All release assets are licensed under the Desert Ant Labs Source-Available License at [https://license.desertant.com](https://license.desertant.com).
